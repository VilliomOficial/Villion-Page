# Villion

Site institucional da **Villion**, empresa que desenvolve aplicações web sob medida e automações de processos para empresas. A Villion conecta as ferramentas que a empresa já usa, como WhatsApp, planilhas, ERP e sistemas de pagamento, para tirar o trabalho repetitivo da equipe.

## Sobre o site

É uma página única e estática, feita para ser publicada no **GitHub Pages**. Não precisa de build, servidor nem dependências: todo o HTML, CSS e JavaScript está em um único arquivo.

### Seções

- **Início:** título principal e uma automação de exemplo rodando ao vivo. O visitante escolhe entre três cenários (pedido no WhatsApp, cobrança mensal e agendamento) e vê cada etapa acontecer, com um registro da execução ao lado.
- **Serviços:** automação de processos, aplicações web sob medida, integrações e APIs, e painéis de dados.
- **O que dá pra automatizar:** comparação entre como a tarefa é feita hoje e como fica automatizada.
- **Como trabalhamos:** as quatro etapas do processo (diagnóstico, protótipo, construção e acompanhamento) e as tecnologias usadas.
- **Contato:** botão para conversar pelo WhatsApp, com o número e o e-mail escritos logo abaixo.

### Recursos

- Layout responsivo, do celular ao desktop.
- Navegação por teclado com foco visível e link para pular direto ao conteúdo.
- A animação respeita a preferência do sistema por menos movimento.
- Logo em SVG, que fica nítida em qualquer tamanho.

## Tecnologias

- HTML5
- CSS3: variáveis, Grid e Flexbox
- JavaScript puro, sem bibliotecas
- Fontes [Bricolage Grotesque](https://fonts.google.com/specimen/Bricolage+Grotesque) e [Instrument Sans](https://fonts.google.com/specimen/Instrument+Sans), do Google Fonts

## Estrutura

```
.
├── index.html   # página completa (HTML, CSS e JavaScript)
└── README.md
```

## Rodar localmente

Abra o `index.html` direto no navegador ou, se preferir, suba um servidor local:

```bash
python -m http.server 8000
```

Depois, acesse `http://localhost:8000`.

## Publicar no GitHub Pages

1. Envie o `index.html` para a raiz da branch `main` do repositório.
2. No repositório, abra **Settings → Pages**.
3. Em **Source**, escolha **Deploy from a branch**, a branch `main` e a pasta `/ (root)`, e clique em **Save**.
4. Em alguns minutos o site fica disponível em `https://<seu-usuario>.github.io/<nome-do-repositorio>/`.

Para usar um domínio próprio, informe o domínio em **Custom domain** na mesma tela e configure o DNS conforme a [documentação do GitHub Pages](https://docs.github.com/pt/pages/configuring-a-custom-domain-for-your-github-pages-site).

## Personalização

Os pontos mais comuns de edição ficam todos no `index.html`:

| O que mudar | Onde procurar |
| --- | --- |
| Cores da marca | variáveis no início do `<style>` (`--violeta` é o azul principal e `--grafite` é o azul-marinho) |
| Textos das seções | dentro de cada `<section>` |
| Exemplos da automação ao vivo | objeto `cenarios` no `<script>` |
| WhatsApp e e-mail | seção `#contato` |

## Contato

- **WhatsApp:** +55 (12) 9814-8136
- **E-mail:** villiomoficial@gmail.com

---

© 2026 Villion. Todos os direitos reservados.
