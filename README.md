# The Boys — Beat 'em Up

Prototipo arcade tipo *Cadillacs and Dinosaurs* ambientado en *The Boys*.

## Jugar

Opción rápida — un solo archivo:
1. Genera `the-boys-game.html` (ver "Build" abajo) o usa la versión liberada.
2. Doble clic en el navegador. Funciona sin servidor.

Desarrollo local:
```bash
# Desde la carpeta del proyecto
python -m http.server 5173
# Abre http://localhost:5173
```

## Controles

| Acción | Teclado | Móvil |
|---|---|---|
| Mover | WASD / flechas | Joystick |
| Ataque rápido (combo ×3) | J | RÁP |
| Ataque fuerte / lanzador | K | FUER |
| Especial | L | ESP |
| Saltar | Espacio | (botón ▲ doble) |
| Cambiar de personaje | Q | CAMBIO |
| Iniciar / reiniciar | Enter | START |

## Cadena de combo

- `J → J → J`: jab → cross → patada
- `J → J → K`: uppercut lanzador (levanta al enemigo, jugglable)
- En el aire + J: ataque aéreo

## Estructura

```
.
├── index.html      # Juego completo (HTML+CSS+JS en un solo archivo)
└── assets/         # Sprites de personajes y enemigos + fondos de nivel
```

## Build del archivo monolítico

Genera `the-boys-game.html` con todas las imágenes embebidas como base64:

```powershell
$base = "."
$html = Get-Content "$base\index.html" -Raw
Get-ChildItem "$base\assets" -Filter *.png | ForEach-Object {
  $b64 = [Convert]::ToBase64String([IO.File]::ReadAllBytes($_.FullName))
  $html = $html.Replace("assets/$($_.Name)", "data:image/png;base64,$b64")
}
[IO.File]::WriteAllText("$base\the-boys-game.html", $html, [Text.UTF8Encoding]::new($false))
```

## Personajes

- **El Patriota** — láser ocular como especial
- **Carnicero** — palanca con shockwave
- **Luz Estrella** — haz de luz desde las manos

## Niveles

1. Calles de la Ciudad
2. Almacén Abandonado
3. Laboratorio de Vought
4. Puerto Industrial
5. Torre Vought

## Tecnología

JavaScript vanilla + Canvas 2D. Sin dependencias.
