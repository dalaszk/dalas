# Página Intermediária com Pop-up de Desconto

Esta é uma página intermediária criada para resolver problemas de suspensão no Google Ads, usando o screenshot da sua loja como fundo e um pop-up atrativo para capturar leads.

## Arquivos Incluídos

- `index.html` - Página principal
- `styles.css` - Estilos e animações
- `script.js` - Funcionalidades JavaScript
- `background.png` - Screenshot otimizado da sua loja
- `README.md` - Este arquivo de documentação

## Como Funciona

1. **Página de Entrada**: O usuário chega na página e vê o fundo da sua loja desfocado
2. **Pop-up Automático**: Após 0.5 segundos, aparece o pop-up com a oferta de desconto
3. **Captura de Lead**: O usuário insere o email para "registrar"
4. **Redirecionamento**: Após inserir o email, é redirecionado para sua loja principal

## Personalização

### Alterar URL de Redirecionamento

No arquivo `script.js`, linha 3, altere a URL:

```javascript
redirectUrl: 'https://sua-oferta-principal.com',
```

### Alterar Textos

No arquivo `index.html`, você pode modificar:

- Título principal: `RÉDUCTION JUSQU'À 80%`
- Subtítulo: `NOUS AVONS PRÉPARÉ UNE RÉDUCTION SPÉCIALE...`
- Texto do botão: `REGISTRE`

### Alterar Cores

No arquivo `styles.css`, procure por:

- `#e74c3c` - Cor vermelha principal
- `#f39c12` - Cor do badge de desconto
- Gradientes e sombras podem ser ajustados

## Como Hospedar

### Opção 1: Hospedagem Simples
1. Faça upload de todos os arquivos para seu servidor web
2. Acesse via navegador para testar
3. Use essa URL nos seus anúncios do Google Ads

### Opção 2: GitHub Pages (Gratuito)
1. Crie um repositório no GitHub
2. Faça upload dos arquivos
3. Ative o GitHub Pages nas configurações
4. Use a URL fornecida pelo GitHub

### Opção 3: Netlify (Gratuito)
1. Arraste a pasta com os arquivos para netlify.com
2. Receba uma URL instantânea
3. Personalize o domínio se desejar

## Funcionalidades Técnicas

- **Responsivo**: Funciona em desktop e mobile
- **Animações**: Efeitos visuais profissionais
- **Validação**: Verifica se o email é válido
- **Armazenamento**: Salva o email no localStorage do navegador
- **Redirecionamento**: Automático após captura do lead

## Dicas para Google Ads

1. **URL Limpa**: Use uma URL simples e profissional
2. **Velocidade**: A página carrega rapidamente
3. **Mobile-Friendly**: Totalmente otimizada para mobile
4. **Experiência do Usuário**: Interface intuitiva e atrativa

## Suporte Técnico

Se precisar de ajustes ou tiver dúvidas sobre a implementação, você pode:

1. Modificar os textos diretamente no HTML
2. Ajustar cores no CSS
3. Alterar o comportamento no JavaScript
4. Trocar a imagem de fundo substituindo `background.png`

## Próximos Passos

1. Teste a página em diferentes dispositivos
2. Configure o URL de redirecionamento correto
3. Faça upload para seu servidor
4. Configure seus anúncios do Google Ads com a nova URL
5. Monitore as conversões e ajuste conforme necessário

