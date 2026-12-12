# Análisis técnico: cómo vuela Icarus 2.14.0 y cómo se bloquea

Fuentes leídas directamente:

* `Icarus-Forge-2.14.0-sources.jar` (el que adjuntaste).
* **Caelus 3.2.0+1.20.1**, código fuente de `github.com/TheIllusiveC4/Caelus` (rama `1.20.x`, `forge/gradle.properties` dice
  `mod_version=3.2.0+1.20.1`, la misma versión que usa tu servidor). Hizo falta porque **Icarus no implementa el vuelo por sí
  mismo: se lo delega a Caelus**, y sin leer Caelus no se puede entender dónde se corta.

Las referencias `Clase:línea` son de esos archivos.

## 1. Resumen en una frase

Icarus no tiene un sistema de vuelo propio. Mientras llevas alas, **añade un modificador `+1.0` al atributo
`caelus:fall_flying`**; Caelus convierte ese atributo en "puede planear como con una elytra"; y el "aleteo" (el impulso al
pulsar W) es una suma a la velocidad que calcula **solo el cliente** cuando el jugador ya está planeando.

## 2. Respuestas a tus 10 preguntas

**1. ¿Cómo detecta Icarus que un jugador tiene alas?**
`IcarusHelper.hasWings(LivingEntity)` (`IcarusHelper:108`) llama al predicado estático `hasWings`, que `forge/entrypoints/Main:36-39`
fija con Curios: `CuriosApi.getCuriosInventory(entity)...isEquipped(stack -> stack.getItem() instanceof WingItem)`. Las alas
viven en el slot Curios `back` (`data/curios/tags/items/back.json`, `data/icarus/curios/entities/has_wings.json`). No hay
nada de "equipar" propio: es Curios. Por eso se pueden equipar y se ven aunque no puedan volar: el render usa
`getEquippedWings` (`WingsLayer:45`), no el permiso de vuelo.

**2. ¿Cómo se activa el aleteo?**
En dos pasos: (a) **permiso**: `forge/EventHandler.onPlayerTick` (`EventHandler:25-47`, evento `TickEvent.PlayerTickEvent`, fase
START, ambos lados) añade `WINGS_FLIGHT` (+1.0, UUID `4b6eac76-f013-4382-8b22-5d43bc37939c`, "icarus_wings") al atributo
`caelus:fall_flying` cuando `hasWings`; (b) **impulso**: `EventHandler:49-53` llama en el cliente a `IcarusClient.onPlayerTick`
(`IcarusClient:22-43`), que si `isFallFlying() && hasWings && zza > 0` suma a `deltaMovement` un vector en la dirección de la
mirada (`wingsSpeed`, x2.75 casi en vertical, reducido por armadura si `armorSlows`).

**3. ¿Cómo se activa el planeo?**
Lo hace Caelus, no Icarus. Con el atributo >= 1.0 (`CaelusApiImpl.canFallFly:66-95` → `ALLOW`):
`MixinLocalPlayer.caelus$checkFlight` → `ClientMixinHooks.checkFlight:35-52` ejecuta cada `aiStep` del cliente
`startFallFlying()` en cuanto el jugador está en el aire (no en suelo, agua ni con levitación) y envía `CPacketFlight`.
No hace falta pulsar nada: **basta con dejar el suelo con alas**. El servidor responde en `CPacketFlight.handle:41-55`
(`startFallFlying()` si el resultado no es `DENY`).

**4. ¿Cómo se mantiene el estado de planeo?**
`MixinLivingEntity:44-47` parchea `LivingEntity.updateFallFlying` (servidor): cada tick pasa el flag de planeo por
`MixinHooks.canFly:31-41`: `DENY` → siempre `false`; `DEFAULT` → comportamiento vanilla (solo con elytra); `ALLOW` → se mantiene
mientras no toques suelo, no vayas montado y no tengas levitación. `Caelus.playerTick:66-80` hace lo mismo para la elytra vanilla
(modificador propio UUID `5b6c3728-...`). Icarus solo interviene para **cortar** el planeo (`IcarusHelper.onFallFlyingTick:37-106`,
solo se llama mientras planeas: dimensión prohibida, efecto Flightless, ala rota, agacharse con `canSlowFall`, hambre).

**5. ¿Cómo se aplican los impulsos?**
Solo en `IcarusClient.onPlayerTick:37-39` con `player.setDeltaMovement(...)` en el **cliente**. Horizontal y vertical salen de la
misma fórmula (vector de mirada), no hay impulso "vertical" separado: subir es mirar arriba y pulsar W.

**6. ¿Cómo se procesan los paquetes de vuelo del cliente?**
* `ApplyBoostPacket.handle` (`ApplyBoostPacket:19-31`): **solo resta hambre** (`causeFoodExhaustion`). No valida nada, no aplica
  ningún impulso y no puede usarse para bloquear: el servidor jamás ve el impulso, solo la posición resultante.
* `CPacketFlight` de Caelus: inicia el planeo en el servidor si `canFallFly != DENY` (ver 3).
* Vanilla: movimiento del jugador (el servidor lo acepta salvo velocidades absurdas) y `ServerboundPlayerCommandPacket`
  `START_FALL_FLYING` (requiere elytra).

**7. ¿Qué eventos de Forge usa?**
Icarus: `TickEvent.PlayerTickEvent` (START), `PlayerEvent.PlayerLoggedInEvent` (sincroniza config), `ServerStartingEvent`,
y en cliente `FMLClientSetupEvent`, `RegisterColorHandlersEvent.Item`, `EntityRenderersEvent.AddLayers/RegisterLayerDefinitions`.
Caelus: `PlayerTickEvent` (ambas fases) y `EntityAttributeModificationEvent` (añade el atributo a todos los seres vivos).

**8. ¿Qué métodos y condiciones controlan cada mecánica?**

| Mecánica | Método | Condición |
|---|---|---|
| Permiso de vuelo | `EventHandler.onPlayerTick` | `hasWings` → modificador +1.0 en `caelus:fall_flying` |
| Inicio del planeo | `ClientMixinHooks.checkFlight` + `CPacketFlight` | `canFallFly == ALLOW` y en el aire |
| Mantener el planeo | `MixinHooks.canFly` | `ALLOW` y no en suelo/montura/levitación |
| Impulso (aleteo) | `IcarusClient.onPlayerTick` | `isFallFlying && hasWings && zza > 0` |
| Cortar el vuelo | `IcarusHelper.onFallFlyingTick` | solo si ya planeas |
| Caída lenta tras cortar | `IcarusHelper.stopFlying` + `onPlayerTick` | fuerza `y = -0.4` y `fallDistance = 0` hasta tocar suelo |

**9. ¿Qué permite interceptarlo desde otro mod?**
* **El atributo `caelus:fall_flying`** (API pública de Caelus, documentada: `<= 0` = `DENY`). Es el punto por el que pasa **todo**.
* Los campos estáticos públicos `IcarusHelper.hasWings` / `getEquippedWings` (marcados `@ApiStatus.Internal`).
* Eventos de Forge en la misma fase que Icarus (se puede deshacer su impulso, ver `ClientBoostLimiter`).
* Mixins sobre `IcarusHelper.hasWings`, `IcarusClient.onPlayerTick`, `EventHandler.onPlayerTick`.
* **No existen** eventos ni API de permisos de Icarus: `IcarusHelper.getConfigValues(entity)` ignora la entidad y devuelve una
  configuración global (`IcarusHelper:117-119`), así que no sirve para restringir por jugador.

**10. ¿Qué bloquea el vuelo sin tocar equipamiento ni render?**
Poner el atributo de Caelus en `DENY` solo para ese jugador. Las alas siguen en Curios, `WingsLayer` sigue dibujándolas
(no consulta el permiso) y `CapeLayerMixin` sigue ocultando la capa. Es lo que hace este mod.

## 3. ¿Y el efecto Flightless? No es la solución correcta

`FlightlessStatusEffect` es una clase **vacía** (`FlightlessStatusEffect:6-11`): no contiene lógica. Solo lo mira
`IcarusHelper.onFallFlyingTick:55-66`, que **únicamente se ejecuta si ya estás planeando**. Consecuencias (comprobadas en el código):

1. **No impide empezar**: `EventHandler:42-46` vuelve a poner el modificador cada tick y Caelus vuelve a iniciar el planeo.
   El resultado es un bucle de iniciar/cortar cada 1-2 ticks, no un bloqueo.
2. **No bloquea el impulso**: `IcarusClient.onPlayerTick` se ejecuta *después* y no comprueba Flightless, así que en cada
   tick en que el cliente cree que planea, el impulso se aplica.
3. Cada corte llama a `stopFlying`, que activa la caída lenta: velocidad vertical forzada a `-0.4` y **sin daño de caída**
   hasta tocar suelo. No es "caer por gravedad".
4. Mensaje de Action Bar azul de Icarus repetido en cada ciclo, efecto visible y quitable con leche o `/effect clear`.

## 4. Por qué falló la 1.0.1 y qué hace la 1.0.2

La 1.0.1 aceptaba que el jugador planeara y trataba de limitar la altura (techo de altura y recorte del impulso). Con eso no se
puede bloquear el aleteo: el impulso es del cliente, el planeo se mantiene, y cualquier margen/tolerancia o la propia física del
planeo (convertir velocidad en altura) deja volar. La 1.0.2 **no deja que el planeo exista**.

Para el jugador sin entrenamiento, con alas y sin elytra, el servidor añade al atributo `caelus:fall_flying` un modificador
`MULTIPLY_TOTAL -1.0`. `AttributeInstance` calcula `ADDITION → MULTIPLY_BASE → MULTIPLY_TOTAL`, así que el resultado es
`(0.1 + 1.0) * (1 - 1) = 0` → `DENY`, sea cual sea el resto de modificadores. Se sincroniza al cliente (el atributo es
"syncable"). Efectos, cada uno comprobado contra el código de Caelus:

* **Cliente**: `checkFlight` devuelve `false`; no inicia el planeo ni envía `CPacketFlight`. Saltar es un salto normal.
* **Servidor**: `updateFallFlying` fija el flag a `false` cada tick; `CPacketFlight` se ignora; sin planeo, `IcarusClient.onPlayerTick`
  (que exige `isFallFlying`) no hace nada. Las alas, su equipamiento y su render no se tocan.
* **`/ucflight lock` en pleno vuelo**: se pone el modificador y se llama a `stopFallFlying()` en ese mismo tick; no se activa
  la caída lenta de Icarus (no se llama a `stopFlying`), el jugador cae con su gravedad normal.
* **`/ucflight unlock`**: se quita solo nuestro modificador; el de Icarus sigue ahí y el vuelo vuelve en el acto, intacto.
* **Cliente modificado**: aunque finja planear, el servidor ve `isFallFlying() == false` y rechaza `CPacketFlight`. Con
  `allow-flight=false` (valor por defecto de `server.properties`), vanilla además puede expulsar al jugador que se mantenga
  flotando o subiendo sin tocar bloques ("Flying is not enabled on this server", ~4 s) porque ya no cuenta como planeador.
  Aviso honesto: en vanilla el movimiento de un jugador lo calcula su cliente y el servidor solo valida velocidades absurdas;
  un cliente totalmente manipulado puede mover su posición como quiera. Este mod garantiza que el *estado de vuelo* lo manda el
  servidor, no que sustituya a un anticheat de movimiento.
* **Elytras vanilla**: si el jugador lleva una elytra utilizable el bloqueo NO se aplica (DENY también bloquearía la elytra),
  y en ese caso el cliente deshace el impulso de Icarus (`ClientBoostLimiter`). Sin alas, el mod ni se entera de la elytra.

No hay mixins: todo pasa por el atributo público de Caelus y por eventos de Forge, así que no hay riesgo de conflicto con los
mixins de Icarus (`icarus.mixins.json`, `icarus.forge.mixins.json`) ni de objetivos que cambien de firma.
