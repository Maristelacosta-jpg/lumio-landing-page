# Lumio — landing page

Landing page responsiva em português para a Lumio, uma plataforma fictícia de análise de dados. O projeto usa HTML, CSS e JavaScript puros, sem dependências ou etapa de compilação.

## Abrir localmente

Você precisa apenas de um navegador. Abra `index.html` diretamente ou inicie um servidor local:

```bash
python3 -m http.server 4173
```

Depois, visite <http://localhost:4173>.

## Publicação

Cada push para a branch `main` publica o site automaticamente no GitHub Pages por meio do workflow em `.github/workflows/pages.yml`.

Para habilitar na primeira vez, acesse **Settings → Pages** no repositório e selecione **GitHub Actions** como origem de publicação. Acompanhe a execução em **Actions**. Quando terminar, o site estará em:

<https://maristelacosta-jpg.github.io/lumio-landing-page/>

## Personalizar

- Edite o conteúdo em `index.html`.
- Ajuste o visual e os breakpoints responsivos em `styles.css`.
- Altere o menu mobile e as animações em `script.js`.

Os formulários e links de demonstração são apenas exemplos visuais; conecte-os aos serviços reais antes de usar em produção.
