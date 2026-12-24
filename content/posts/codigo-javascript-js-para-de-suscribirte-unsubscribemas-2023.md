---
title: "Código javascript (js) para de-suscribirte (unsubscribe)masivamente de todos los"
date: 2023-12-01T19:32:36-06:00
draft: true
tags: ["git", "multimedia"]
categories: ["guias"]
summary: "CÓDIGO JAVASCRIPT (JS) PARA DE-SUSCRIBIRTE (UNSUBSCRIBE)MASIVAMENTE DE TODOS LOS CANALES EN YOUTUBE CON CUALQUIER…"
---
Ingresar al apartado de suscripciones de su cuenta google en youtube:
[youtube.com/feed/channels](youtube.com/feed/channels)

Coloca el siguiente cogido en la consola del navegador (F12 en su mayoría).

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

**Fuente:** [github.com/kejioz/yt-mass-unsubscribe](github.com/kejioz/yt-mass-unsubscribe)
