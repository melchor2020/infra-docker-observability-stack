# Checklist de Hardening para Servidores Linux en Producción

**Autor:** Melchor Armando Morales García  
**Contexto:** Endurecimiento base de hosts Linux y entornos Docker  
**Enfoque:** Mínimo privilegio, reducción de superficie de ataque y trazabilidad

## Acceso y autenticación

- [ ] Deshabilitar el inicio de sesión directo de `root` por SSH (`PermitRootLogin no`).
- [ ] Exigir autenticación únicamente mediante llaves SSH (`PasswordAuthentication no`).
- [ ] Restringir el acceso administrativo por IP, VPN o bastión cuando aplique.

## Red y defensa perimetral

- [ ] Activar firewall (`ufw` o `nftables`) con política por defecto `DENY` en tráfico entrante.
- [ ] Instalar y ajustar `fail2ban` para bloquear intentos repetidos de fuerza bruta.
- [ ] Exponer únicamente los puertos estrictamente necesarios (por lo general `80`/`443` detrás de proxy o túnel).

## Sistema operativo y contenedores

- [ ] Habilitar actualizaciones de seguridad automáticas o ventanas de parcheo controladas.
- [ ] Evitar ejecutar procesos o contenedores como `root` si no es indispensable.
- [ ] Mantener secretos, tokens y contraseñas fuera de Git (`.env` en `.gitignore`).
- [ ] Verificar respaldos y pruebas periódicas de restauración antes de cambios mayores.
