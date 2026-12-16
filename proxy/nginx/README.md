# nginx global

Proxy inverso compartido para todos los backends y frontends en Docker. Cada app se publica por nombre en el puerto 80:

| URL | Contenedor |
| --- | --- |
| `http://api-rbac.localhost` | `net-api-rbac:3500` |
| `http://react-dashboard.localhost` | `react-dashboard-app:8080` |
| `http://react-dashboard.localhost/api/` | `net-api-rbac:3500` (la API por el mismo origen del dashboard) |

El dashboard consume la API por su propio origen para que la cookie de sesión (`SameSite=Strict`) funcione. `http://api-rbac.localhost` sigue disponible para Scalar, Postman u otros clientes.

## Iniciar

```powershell
cd proxy/nginx
docker compose up -d
```

Crea la red `proxy_network` (`172.30.0.0/16`). Las apps se unen a ella como red externa.

## Agregar una app

1. En el `compose` de la app, une el servicio a la red y no publiques su puerto:

    ```yaml
    services:
      app:
        container_name: mi-app
        expose:
          - "8080"
        networks:
          - proxy_network

    networks:
      proxy_network:
        external: true
        name: proxy_network
    ```

2. Copia `conf.d/_app.conf.example` como `conf.d/mi-app.conf` y cambia `server_name` y `$upstream` por el nombre del contenedor y su puerto.
3. Recarga nginx sin reiniciarlo:

    ```powershell
    docker compose exec nginx nginx -t
    docker compose exec nginx nginx -s reload
    ```

Usa nombres de contenedor únicos en `$upstream`: en una red compartida, un nombre genérico como `app` puede existir en varios proyectos.

## Cómo funciona

- `conf.d/00-default.conf`: usa el DNS interno de Docker (`127.0.0.11`) y responde `404` a cualquier nombre que no tenga app. El `upstream` va en una variable para que nginx arranque aunque alguna app esté apagada; esa app responde `502` hasta que vuelva.
- `snippets/proxy.conf`: encabezados comunes. `X-Forwarded-For $remote_addr` reemplaza cualquier valor que mande el cliente, y los encabezados `Upgrade` y `Connection` permiten WebSockets (por ejemplo, la recarga en caliente de Vite).
- Las apps .NET que lean `X-Forwarded-For` deben confiar en esta red: `FORWARDEDHEADERS__KNOWNNETWORKS__0=172.30.0.0/16`.

## Nombres `*.localhost`

Chrome, Edge, Firefox y `curl.exe` resuelven cualquier `*.localhost` a `127.0.0.1` sin configuración. Si otra herramienta no lo resuelve, agrégalo a `C:\Windows\System32\drivers\etc\hosts`:

```text
127.0.0.1 api-rbac.localhost
```

Si el puerto 80 está ocupado en Windows (por ejemplo, por IIS), detén ese servicio o cambia el puerto publicado a `"8080:80"` y usa `http://api-rbac.localhost:8080`.
