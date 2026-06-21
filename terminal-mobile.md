# Terminal sur téléphone

Guide pour utiliser un terminal sur mobile (Android / iOS).

---

## Android

### Option 1 — Termux (recommandé)

1. Installer **Termux** depuis [F-Droid](https://f-droid.org/packages/com.termux/) (éviter le Play Store, version obsolète).
2. Mettre à jour les paquets :
   ```sh
   pkg update && pkg upgrade
   ```
3. Installer les outils courants :
   ```sh
   pkg install git curl wget python nodejs
   ```
4. Accès au stockage du téléphone :
   ```sh
   termux-setup-storage
   ```

### Option 2 — UserLAnd

- Permet d'installer une distribution Linux complète (Ubuntu, Debian…) sans root.
- Disponible sur le Play Store.

---

## iOS

### Option 1 — a-Shell

- Application gratuite sur l'App Store.
- Inclut Python, Lua, TeX, Git, SSH.
- Commandes POSIX de base disponibles.

### Option 2 — iSH

- Émule un environnement Alpine Linux.
- Disponible sur l'App Store.
- Installer des paquets avec `apk add <paquet>`.

### Option 3 — SSH vers un serveur distant

Si vous avez un serveur, connectez-vous depuis l'app **Blink Shell** ou **Termius** :
```sh
ssh user@mon-serveur.com
```

---

## Utiliser Claude Code depuis le terminal mobile

Une fois Termux ou iSH installé :

```sh
# Installer Node.js (si pas déjà fait)
pkg install nodejs   # Termux
apk add nodejs npm   # iSH / Alpine

# Installer Claude Code
npm install -g @anthropic-ai/claude-code

# Lancer
claude
```

---

## Conseils

- Connecter un **clavier Bluetooth** améliore grandement l'expérience.
- Utiliser **tmux** pour garder les sessions actives en arrière-plan :
  ```sh
  pkg install tmux
  tmux new -s main
  ```
- Pour copier-coller dans Termux : appui long sur l'écran.
