<p align="center">
  <img src="./docs/brand/gamesLogo.svg" width="84" alt="O Melhor Site · Space Invaders">
</p>

# O Melhor Site · Space Invaders

Versão original do jogo em Python. A nave defende a Terra de vagas de invasores. [Jogar no O Melhor Site](https://omelhorsite.pt/en/games/spaceinvaders).

<p align="center">
  <img src="./spaceinvaders.png" width="460" alt="Space Invaders">
</p>

## Compilar para a web

Com Python 3.11, cria um ambiente virtual e compila o jogo com o pygbag.

```sh
cd spaceinvaders
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
pygbag --build main.py
```

O resultado fica em `build/web/`. O [Dockerfile](Dockerfile) mostra como a versão original acrescenta os scripts do site.

## No site

Desde 2026-11-03, o site usa uma adaptação em TypeScript e Canvas em `omelhorsite/frontend/components/games/spaceinvaders/engine.ts`. Replica nessa versão as alterações às regras feitas aqui.
