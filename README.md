# Lumio — landing page

Landing page responsiva em português para a Lumio, uma plataforma fictícia de análise de dados. O projeto usa HTML, CSS e JavaScript puros, sem dependências ou etapa de compilação.

## Abrir localmente

Você precisa apenas de um navegador. Abra `index.html` diretamente ou inicie um servidor local:

```bash
python3 -m http.server 4173
```

Depois, visite <http://localhost:4173>.

## Publicação

Na primeira vez, habilite a publicação no repositório: abra **Settings → Pages**, escolha **GitHub Actions** em **Build and deployment** e salve. Depois, em **Actions**, execute novamente **Deploy to GitHub Pages** se a execução estiver aguardando aprovação. A partir daí, cada push para `main` publica o site automaticamente pelo workflow em `.github/workflows/pages.yml`.

Quando a publicação concluir, o site estará em:

<https://maristelacosta-jpg.github.io/lumio-landing-page/>

## Personalizar

- Edite o conteúdo em `index.html`.
- Ajuste o visual e os breakpoints responsivos em `styles.css`.
- Altere o menu mobile e as animações em `script.js`.

Os formulários e links de demonstração são apenas exemplos visuais; conecte-os aos serviços reais antes de usar em produção.
