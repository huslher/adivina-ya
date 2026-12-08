# Adivina Ya

Juego de adivinar palabras para Android. Te pones el teléfono en la frente (horizontal) y tus amigos te dan pistas.

- **Pantalla hacia el techo** = ¡acierto!
- **Pantalla hacia el suelo** = pasar
- 12 categorías incluidas, y puedes crear las tuyas en Configuración
- Configuración: tiempo por ronda (30 s a 5 min), sonido de suspenso en los últimos 15 s, sonidos, vibración, sensibilidad y prueba del sensor

## Obtener el APK con GitHub (sin instalar nada)

1. Crea un repositorio vacío en GitHub (por ejemplo `adivina-ya`).
2. En esta carpeta:
   ```
   git init
   git add .
   git commit -m "Adivina Ya: juego de adivinar palabras con inclinación y temporizador"
   git branch -M main
   git remote add origin https://github.com/TU_USUARIO/adivina-ya.git
   git push -u origin main
   ```
3. En GitHub, ve a **Actions → Compilar APK**, espera unos 3–5 minutos y descarga el artefacto **AdivinaYa-apk** (un .zip que contiene `AdivinaYa.apk`).
4. Pasa el APK al teléfono, ábrelo y acepta "instalar apps de origen desconocido".

## Con Android Studio

Abre la carpeta y usa **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.

## Dónde cambiar cosas

- Palabras, categorías, colores y sonidos: `app/src/main/assets/index.html` (lista `BUILTIN`).
- Sensor, pantalla completa y vibración: `app/src/main/java/com/hugolima/adivinaya/MainActivity.java`.
