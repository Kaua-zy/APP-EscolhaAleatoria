# 🎮 Game Picker Web

App web para sortear aleatoriamente qual jogo jogar hoje! Funciona direto no navegador, sem instalação.

🔗 **[Jogar agora →](https://SEU-USUARIO.github.io/game-picker)**

## Jogos incluídos

- God of War
- GTA V
- Red Dead Redemption 2
- The Last of Us Part I
- Cyberpunk 2077
- Elden Ring
- Baldur's Gate 3
- Hogwarts Legacy

## Como subir no GitHub Pages (grátis)

### 1. Crie o repositório

```bash
git init
git add .
git commit -m "feat: Game Picker web app"
```

Acesse [github.com/new](https://github.com/new), crie um repositório chamado `game-picker`, depois:

```bash
git remote add origin https://github.com/SEU-USUARIO/game-picker.git
git branch -M main
git push -u origin main
```

### 2. Ative o GitHub Pages

1. No repositório, clique em **Settings**
2. No menu lateral, clique em **Pages**
3. Em "Source", selecione **Deploy from a branch**
4. Selecione a branch **main** e pasta **/ (root)**
5. Clique em **Save**

Em 1-2 minutos o app estará disponível em:
```
https://SEU-USUARIO.github.io/game-picker
```

## Personalizar jogos

Edite o array `games` dentro do `index.html`:

```javascript
{ 
  name: "Nome do Jogo", 
  image: "URL_DA_CAPA", 
  genre: "Gênero", 
  year: 2024, 
  studio: "Estúdio" 
}
```

Para pegar a capa de qualquer jogo do Steam:
```
https://cdn.akamai.steamstatic.com/steam/apps/STEAM_APP_ID/header.jpg
```
