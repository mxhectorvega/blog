---
title: "Cómo desuscribirte en masa de canales de YouTube con JavaScript"
date: 2023-12-01T19:32:36-06:00
draft: false
tags: ["youtube", "javascript", "navegador", "trucos"]
categories: ["guias"]
summary: "Script que corre en la consola del navegador y va desuscribiéndose de todos tus canales de YouTube uno por uno."
---
Hay una forma bastante bruta de limpiar tu lista de suscripciones de YouTube: un script que corre en la consola del navegador y va pulsando el botón de notificaciones de cada canal, luego "Desuscribirse" y confirma el diálogo. Es rápido, pero no tiene vuelta atrás, así que piénsalo antes de lanzarlo.

## Pasos

1. Entra a tu lista de suscripciones: [youtube.com/feed/channels](youtube.com/feed/channels)
2. Abre la consola del navegador (normalmente con F12).
3. Pega el siguiente código y dale Enter.

```javascript
var i=0;
var elems = document.querySelectorAll("#notification-preference-button > ytd-subscription-notification-toggle-button-renderer-next > yt-button-shape > button")
var myVar = setInterval(myTimer,250); //increase the timer ms if it the script doesn't work

function myTimer(){
    elems[i].click();

    setTimeout(function(){
        var unsubcribe = document.querySelector("#items > ytd-menu-service-item-renderer:nth-child(4)");
            unsubcribe.click();
    },150); //increase the timer ms if it the script doesn't work

    setTimeout(function(){
        var confirm = document.querySelector("#confirm-button > yt-button-shape > button");
            confirm.click();
    },150); //increase the timer ms if it the script doesn't work
    i++;
}
```

Si el script no avanza, sube los milisegundos de los temporizadores: YouTube tarda más en pintar el menú según tu conexión.

**Fuente:** [github.com/kejioz/yt-mass-unsubscribe](github.com/kejioz/yt-mass-unsubscribe)
