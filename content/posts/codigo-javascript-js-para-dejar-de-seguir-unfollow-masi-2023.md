---
title: "Script de JavaScript para dejar de seguir a todos en X (Twitter)"
date: 2023-12-09T17:32:53-06:00
draft: false
tags: ["javascript", "twitter", "x", "automatizacion"]
categories: ["guias"]
summary: "Un script de consola que hace scroll y unfollow masivo en X (antes Twitter), con el código completo y las advertencias de siempre."
---
Entra a la sección de seguidos de tu perfil:

[https://twitter.com/mxhectorvega/following](https://twitter.com/mxhectorvega/following)

Abre la consola del navegador (F12 en la mayoría) y pega este código:

```javascript
(() => {
  const $followButtons = '[data-testid$="-unfollow"]';
  const $confirmButton = '[data-testid="confirmationSheetConfirm"]';

  const retry = {
    count: 0,
    limit: 3,
  };

  const scrollToTheBottom = () => window.scrollTo(0, document.body.scrollHeight);
  const retryLimitReached = () => retry.count === retry.limit;
  const addNewRetry = () => retry.count++;

  const sleep = ({ seconds }) =>
    new Promise((proceed) => {
      console.log(`WAITING FOR ${seconds} SECONDS...`);
      setTimeout(proceed, seconds * 1000);
    });

  const unfollowAll = async (followButtons) => {
    console.log(`UNFOLLOWING ${followButtons.length} USERS...`);
    await Promise.all(
      followButtons.map(async (followButton) => {
        followButton && followButton.click();
        await sleep({ seconds: 1 });
        const confirmButton = document.querySelector($confirmButton);
        confirmButton && confirmButton.click();
      })
    );
  };

  const nextBatch = async () => {
    scrollToTheBottom();
    await sleep({ seconds: 1 });

    const followButtons = Array.from(document.querySelectorAll($followButtons));
    const followButtonsWereFound = followButtons.length > 0;

    if (followButtonsWereFound) {
      await unfollowAll(followButtons);
      await sleep({ seconds: 2 });
      return nextBatch();
    } else {
      addNewRetry();
    }

    if (retryLimitReached()) {
      console.log(`NO ACCOUNTS FOUND, SO I THINK WE'RE DONE`);
      console.log(`RELOAD PAGE AND RE-RUN SCRIPT IF ANY WERE MISSED`);
    } else {
      await sleep({ seconds: 2 });
      return nextBatch();
    }
  };

  nextBatch();
})();
```

**Fuente:** [https://gist.github.com/JamieMason/7580315](https://gist.github.com/JamieMason/7580315)

Ojo: el script va haciendo scroll y clic por lotes, así que déjalo correr y no cierres la pestaña a media faena.
