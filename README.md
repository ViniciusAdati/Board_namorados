# Board dos Namorados 💌

Presente de Dia dos Namorados: uma galeria com estilo retrô, com as fotos e um vídeo dos nossos momentos em ordem cronológica. Cada item tem a data e uma mensagem; ao clicar, ele abre ampliado numa janela.

**🔗 No ar:** https://viniciusadati.github.io/Board_namorados/

## Tecnologias

React · TypeScript · Vite · CSS (componente `RetroGallery`) · GitHub Pages (branch `gh-pages`)

## Estrutura

```
src/RetroGallery.tsx   # galeria: ordem dos itens, datas, mensagens e janela ampliada
src/RetroGallery.css   # visual retrô
public/imagens/        # fotos (1.jpg ... 15.jpg, natal.jpg) e video5.mp4
```

Para trocar fotos ou textos, edite `public/imagens/` e os objetos `momentDates` e `momentTexts` em `RetroGallery.tsx`.

## Como rodar e publicar

```bash
npm install
npm run dev     # local
npm run build   # gera dist/
```

Para publicar, envie o conteúdo de `dist/` para a branch `gh-pages`. O `base` do `vite.config.ts` precisa ser o nome do repositório (`/Board_namorados/`); com outro nome, a página fica em branco.
