# Fantasy project structure (05/11/2026)

## Raíz — operación diaria
```
Token-Manager-Laliga.py      # renovar B2C (refresh / cron / status)
Fantasy-B2c-Manager.py       # manager B2C + cron + WA
Fantasy-Bot-V3.py            # bot principal
Whatsapp-Bot.py              # Green API
tokens.json                  # NO subir (gitignore)
laliga_tokens.json
fantasy_refresh_token.env
validate_fantasy_config.py
api_health_monitor.py
STRUCTURE.md
```

## skills/fantasy/ — núcleo activo
```
live_api.py                  # API canónica
daily_cleanup.py
multi_source_verify.py
VERIFY_MULTIFUENTE.md
API_ROUTES_CANONICAS.md
chupandobanqueta.py
lineup_optimizer.py
dinero_liga.py
mv_delta_predictor.py
mv_plantilla_diario.py
titularidad_logit.py
send_wa_now.py
bid_plan.json                # salida cron 08:00 (informativo)
SKILL.md · MV_ALGORITMO_*.md
```

## Reglas operativas vigentes
1. SISTEMA preferente; clausular rivales solo ROI claro + orden explícita
2. Pujas solo 14:25–14:35 Europe/Madrid · incremento +1000
3. No tocar el 11 salvo lesión/sanción grave
4. CRON 08:00: análisis + token + bid_plan informativo · PROHIBIDO DELETE/accept/bid
5. Datos siempre live (API); snapshots locales = caché

## NO borrar localmente
tokens.json · laliga_tokens.json · fantasy_refresh_token.env
Token-Manager-Laliga.py · Fantasy-B2c-Manager.py · live_api.py
