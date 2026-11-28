# Decisiones

| Decisión | Por qué |
|---|---|
| Usar el repositorio `TR11` en vez de crear `dr-11` | La sesión no puede crear repositorios; `TR11` estaba vacío. Se puede renombrar en Settings |
| Pages y Release los activa el propietario | No hay herramienta para hacerlo desde la sesión |
| Un constructor + agente productor + agente QA (no 5 agentes) | Un solo archivo: 5 autores se pisan y gastan más |
| Licencia MIT | Simple y permisiva para un proyecto personal público |
| Una función `buildGraph` para directo y exportación | Garantiza que el WAV suene igual que la reproducción |
| Probabilidad con tirada determinista (compás, pista, paso) | Mismo resultado al reproducir desde el inicio y al exportar |
| Ruido e impulso de reverb con semilla fija | Mismo timbre en directo y en el WAV |
| El WAV usa la frecuencia de muestreo del dispositivo (44,1 kHz si no hay audio activo) | Evita diferencias de timbre entre directo y exportación |
| Deshacer por instantáneas del estado, 200 pasos | Cubre todas las acciones sin casos especiales; memoria acotada |
| Un arrastre de fader o de carril = un solo paso de deshacer | Evita cientos de pasos por gesto |
| Limitador = compresor rápido + recorte suave | Web Audio no tiene limitador real; nunca supera 0 dBFS |
| Mute/solo actúan sobre la ganancia de la pista | Efecto inmediato; un bombo silenciado no dispara sidechain |
| Rumble como capa sub sintetizada de ataque lento | Suena bien con poco coste; la cadena completa va en v0.2 |
| Hats con buffer metálico pregenerado | Mucho más barato en móvil que 6 osciladores por golpe |
| Faders horizontales | Los verticales fallan en táctil según navegador |
| Móvil: una pista, pads 8×2, carril y pestañas Pista/Efectos/Asistente | Todo cabe en una pantalla con pads de más de 40 px |
| 6 estilos en vez de 4 | El coste extra era mínimo |
| Cada versión publicada se copia en `versiones/vX.Y.Z/` | Permite volver a una versión anterior sin depender de etiquetas (la sesión no puede crearlas) |
| Kits 606 y 707 como variantes de los motores 808 y 909 | Sonidos claramente distintos con muy poco código y sin coste de CPU |
| Presets = kit + afinación + decay + tono | Son parámetros normales: editables y deshacibles |
| Modo Simple por defecto | El público incluye principiantes; Avanzado está a un toque |
| Pads de pasos 4×4 en móvil | Pads de unos 85×60 px; antes 42×54 |
| Vista «Todas» en móvil solo de lectura | Con 16 columnas los pads miden unos 18 px: demasiado pequeños para tocar; tocar la fila abre la pista |
| Grabación con pads cuantizada al paso más cercano | Sencillo y siempre a tempo |
| Sonidos pre-renderizados a buffer (v0.3.0) | 2 nodos por golpe en vez de 4-10; directo y WAV usan los mismos buffers |
| Normalizar cada sonido a un pico fijo por pista | Cambiar de preset no descompensa la mezcla; los niveles se fijaron midiendo, falta ajuste de oído |
| Variante de sonido elegida por compás y paso | Los hats no suenan idénticos y el WAV sigue siendo igual a la reproducción |
| Rumble pre-renderizado (bombo → reverb → filtro → saturación) | Técnica real de rumble sin coste en tiempo de ejecución |
| Play espera a que los sonidos estén generados (unos 100 ms la primera vez) | Evita que falten golpes en el primer compás |
| Limitador del master en AudioWorklet cargado desde una URL `data:` (v0.4.0) | Sin archivos ni red; `blob:` no funciona al abrir el archivo local. Si no hay AudioWorklet se usa el limitador anterior, y el WAV usa el mismo que la reproducción |
| Techo del limitador -1 dBFS, anticipación 5 ms, liberación 120 ms | Margen para conversores y MP3; transparente en golpes de bombo |
| Ganancia del bus ajustada para que el limitador solo toque picos | Medido en los 6 estilos: entre 0 % y 0,08 % de muestras en el techo, RMS entre -16 y -11 dB |
| Graves en mono con cruce Linkwitz-Riley a 120 Hz | Las dos mitades suman plano; estándar de club |
| Sidechain por pista con valores por defecto distintos | Rumble 100 %, hats 30 %: así suena el techno actual |
| Sala de reverb: se conecta solo la elegida | La otra no consume CPU |
| Exportación: diferencia entre dos renders de ~1,5e-5 | Viene del compresor de bus del navegador; por debajo de 1 bit de 16 bits, inaudible |
| Mute, solo y estilo forman parte del patrón (y del deshacer) | Un solo modelo de datos, sin estados paralelos |
