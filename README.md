# Cine compartido

Sala privada para ver una película sincronizada entre dos personas.

## Cómo subirlo a GitHub Pages

1. Crea una cuenta en github.com si no tienes.
2. Botón **+ → New repository**. Nombre: `cine`. Marca **Public**. Crea.
3. En el repo: **Add file → Upload files**, arrastra `index.html` y este `README.md`. Commit.
4. **Settings → Pages**. En *Source* elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`. Save.
5. Espera 1-2 minutos. Tu web queda en `https://TUUSUARIO.github.io/cine/`.

## Cómo se usa

1. Uno entra y pulsa **Crear una sala nueva**. Copia el enlace con **Copiar enlace**.
2. Se lo manda a la otra persona, que lo abre y pone su nombre.
3. Los dos cargan el mismo archivo de película con **Elegir archivo** (o el mismo enlace directo `.mp4`).
4. El anfitrión da play. La reproducción, las pausas y los saltos se replican al instante en el otro lado.
5. Si quieren que cualquiera controle, activa **Permitir que ambos controlen**.

## Notas técnicas

- 100% estático: HTML, CSS y JS en un solo archivo. Sin backend ni base de datos.
- La sincronización usa MQTT por WebSocket sobre el broker público de EMQX. Es gratis y sin registro; los mensajes no se guardan.
- La corrección de desfase se aplica sola cuando la diferencia supera 0,6-0,9 s.
- Cada uno reproduce su copia local del archivo, así que no hay buffering compartido ni límites de peso.
- El audio de un archivo local solo se oye en cada dispositivo. Para verse las caras, usen una llamada aparte.
