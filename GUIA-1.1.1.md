# HoloMines 1.1.1

Copia solo HoloMines-1.1.1.jar a plugins y arranca el servidor. Se generan config.yml, lang y data.db. Para actualizar, detén el servidor, guarda la carpeta de datos y sustituye el JAR. Conserva WorldGuard y su editor si ya tienes regiones vinculadas. Las instalaciones nuevas sin WorldGuard disponen de protección local. En Folia usa selección propia y minas pequeñas dentro de una región de ejecución. La barra de jefe y la selección con WorldEdit se desactivan allí.

## Primeros pasos

Con holomines.admin usa /hm wand o marca las esquinas con /hm pos1 y /hm pos2. Crea la mina con /hm create Aurora. Usa /hm edit Aurora para revisar materiales, protección y salida. Marca una salida segura fuera de los bloques con /hm exit Aurora. Revisa /hm diagnose Aurora antes de iniciar el ciclo.

    /hm set Aurora seconds 60
    /hm set Aurora threshold 20
    /hm auto Aurora
    /hm confirm Aurora

El primer llenado inicia el contador. El 20 % solo sirve para avisar si el chat está activo. Aunque llegue a cero bloques, el siguiente llenado automático espera el plazo. Una orden manual de reinicio es independiente. Si la zona está descargada o no hay salida segura, el llenado puede demorarse.

## Holograma

Usa /hm line Aurora list y pulsa una línea para editarla. Se numeran también las filas condicionales ocultas. Puedes guardar 20 filas de 96 caracteres cada una. Los colores admiten &.

    /hm line Aurora add &bBienvenido a {name}
    /hm line Aurora insert 2 &7Nivel {level}
    /hm line Aurora set 2 &eProgreso {mined}
    /hm line Aurora move 2 4
    /hm line Aurora remove 4
    /hm line Aurora reset

La última orden recupera el diseño original. Variables disponibles

    {title} {blocks} {bar} {status} {hours} {event} {next} {evolution}
    {reward} {name} {left} {total} {percent} {time} {mined} {resets} {level}

## Eventos y progresión

    /hm hours Aurora 8-22
    /hm hours Aurora off
    /hm schedule Aurora add 18:00 15 5 Lluvia de diamantes
    /hm schedule Aurora list
    /hm schedule Aurora remove 18:00
    /hm event Aurora 5 Fiebre minera
    /hm event Aurora 0
    /hm evolve Aurora on
    /hm reward Aurora 100 5
    /hm reward Aurora off

El horario limita el funcionamiento automático. Los eventos diarios usan la hora del servidor, duración en minutos y puntos de bonificación. El ejemplo suma cinco puntos al mineral objetivo en los llenados durante esos 15 minutos. No adelanta el reinicio. Un evento manual tiene prioridad. Si coinciden dos diarios, prevalece la bonificación mayor. La evolución añade un punto por cada mil bloques, hasta cinco.

La recompensa de ejemplo entrega 5 puntos de experiencia por cada 100 bloques válidos en supervivencia por jugador y mina. Cada posición cuenta una vez por llenado. Cambiar esta regla borra los contadores parciales. Empieza desactivada.

## Integraciones opcionales

Un complemento puede escuchar com.joao.holomines.MineSignal mediante Bukkit. Los campos públicos son mine, type, player y count. Para mine se incluye el jugador y el total histórico de la mina. Para reset el jugador es nulo y count indica los llenados. Lleva un contador propio por UUID para misiones personales. Evita premiar dos veces si se activa la XP integrada. No se incluye un motor externo de reglas.

Para respaldar los datos, apaga el servidor y copia la carpeta HoloMines completa. SQLite usa WAL y puede crear data.db-wal y data.db-shm. Espera al apagado normal para que terminen las escrituras pendientes.
