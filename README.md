# Freba

Tablero de tareas de la revista Freba. La web es `index.html`, publicada con GitHub Pages.
Las tareas se guardan en `tareas.json`, dentro del repositorio privado `freba-datos`; cada cambio queda como un commit.

## Conectar un dispositivo

Naiara conecta su dispositivo con una clave de GitHub y pulsa «Invitar» para enviar a las demás un enlace.
Quien abre ese enlace una vez en un dispositivo entra después solo con su usuario y contraseña.

Para crear la clave:

1. En GitHub: Settings > Developer settings > Personal access tokens > Fine-grained tokens > Generate new token.
2. Repository access: Only select repositories, y marca solo `freba-datos`.
3. Permissions: Contents, Read and write.
4. Copia la clave y pégala en la web al entrar.

No subas nunca la clave ni el enlace de invitación a este repositorio: es público. Si se pierde o se filtra, revócala en esa misma página y crea otra.

## Permisos

Naiara crea, edita, asigna y elimina tareas. Laura y Nuria cambian el estado de las suyas y comentan en todas.
Estos permisos los aplica la web; quien tenga la clave podría editar el archivo de datos directamente.
