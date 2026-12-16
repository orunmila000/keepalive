# keepalive

Free GitHub Actions cron that pings one free Render web service per workspace every 10 minutes so it does not go to sleep.
Only public URLs are used here. No secrets.

| Service | URL |
|---|---|
| WestNaira API | https://westnaira-api.onrender.com/health |
| OWO API | https://owo-api-zwos.onrender.com/health |
| Ifá Digital House API | https://api.ifadigitalhouse.online/health |
| World Spiritual Knowledge | https://worldspiritualknowledge.space/ |
| OJÚ AYÉ game server | https://ojuaye-nakama.onrender.com/healthcheck |

Static sites never sleep, so they are not pinged.
