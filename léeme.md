## acepto donaciones
<a href="https://www.paypal.me/60nza10"><img src="https://img.shields.io/badge/don-paypal-blue"></a>

##
<p align="center">
<img src="./assets/sample.gif" alt="sample" width="100%">
</p>

# television

Solucion multiplataforma ligera para ver television (IPTV / TDT) y escuchar radio mundial o espanola a traves de red en POSIX `sh`.

# caracteristicas:
1. Acceso a mas de 7.000 canales televisivos en abierto de todo el mundo (`iptv-org`), TDT espanola (`TDTChannels`) y mas de 70.000 emisoras de radio mundial (cache persistente hasta usar `-R` / `alt-r`) (`Radio Browser`).
2. Totalmente legal y gratuito.
3. Acceso rapido a emisoras y canales de Espana con columnas de Comunidad / Ambito y Pais.
4. Cache local inteligente de 24 horas (`--compressed --http2`) con refresco instantaneo (`-R` o `alt-r`).
5. Favoritos unificados (`alt-f`, sin duplicados) validos para TV global, TDT, Radio Espana y Radio Mundial.
6. Contenido no filtrado.
7. Escrito en estandar POSIX `sh`, portable entre GNU/Linux, macOS, FreeBSD y Android (Termux).

## dependencias:

### Esencial

```text
- Un reproductor capaz de reproducir enlaces m3u8/audio (mpv por defecto en escritorio, termux-open en Android)
- awk (gawk / mawk / busybox awk)
- curl
- jq
- fzf
```

### Opcional

```text
xdotool     - ocultar ventana de terminal al reproducir en X11
notify-send - notificacion al copiar enlace del stream (alt-l)
```

# uso

```text
opciones para television:
 -r     para radio en Espana (TDTChannels con Comunidad y Pais)
 -e     para canales de TV en Espana (TDTChannels con Comunidad y Pais)
 -w     para radio mundial (Catalogo completo de Radio Browser)
 -d     para descargar una lista m3u de iptv-org
 -f     para elegir desde los favoritos
 -E     para editar el archivo de favoritos
 -R     para forzar el refresco de la cache de 24h (combinable: television -R -e)
 -u     para actualizar el script
 -v     para imprimir la version
 [sin bandera] para busqueda global de canales televisivos

atajos dentro del menu fzf:
 enter  reproducir video
 alt-d  reproducir en segundo plano (detach)
 alt-a  reproducir solo audio
 alt-l  obtener enlace del stream
 alt-f  anadir canal/emisora a favoritos (sin duplicados)
 alt-r  refrescar cache y recargar menu al instante
```

Si eres programador o power user y tienes alguna idea sobre como mejorar u optimizar el codigo, manda un pull-request a la rama `dev`.

Si hay alguna estacion de radio o canal televisivo que deseas anadir, manda una peticion a [TDTChannels](https://github.com/LaQuay/TDTChannels), [iptv-org](https://github.com/iptv-org/iptv) o [Radio Browser](https://www.radio-browser.info).

# Creditos a
[playlistmanager](https://github.com/jonniek/mpv-playlistmanager): en la rama `playlist_manager`

#### por las urls:

- [TDTChannels](https://github.com/LaQuay/TDTChannels)
- [iptv-org](https://github.com/iptv-org/iptv)
- [Radio Browser](https://www.radio-browser.info)

## [**volver**](./)
