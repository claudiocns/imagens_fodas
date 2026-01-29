# 🎬 Nano Banana Pro Builder - Deployment Package

## 📦 Arquivos Incluídos:

- `index.html` - Aplicação principal completa
- `test-deploy.html` - Página de teste (opcional)
- `_redirects` - Configuração de redirecionamento do Netlify
- `netlify.toml` - Configurações do Netlify

## 🚀 Como Fazer Deploy no Netlify:

### Método 1: Netlify Drop (Mais Fácil)
1. Acesse: https://app.netlify.com/drop
2. Arraste TODA A PASTA (não só o index.html)
3. Aguarde o upload
4. Site no ar!

### Método 2: Netlify Dashboard
1. Acesse: https://app.netlify.com
2. Faça login (crie conta gratuita)
3. Clique em "Add new site" → "Deploy manually"
4. Arraste a pasta
5. Aguarde deploy
6. Pronto!

## 🧪 Testar Localmente Primeiro:

1. Abra `test-deploy.html` no navegador
   - Se aparecer uma tela roxa com ✅, está funcionando!

2. Abra `index.html` no navegador
   - Se aparecer a interface do app, está tudo certo!

## ⚠️ Solução de Problemas:

### Tela Preta?
- Abra o Console do navegador (F12)
- Veja se há erros em vermelho
- Verifique se os CDNs estão carregando (tab Network)

### Página não encontrada (404)?
- Certifique-se que o arquivo se chama `index.html`
- Verifique se o `_redirects` está na mesma pasta

### Não carrega?
- Teste primeiro localmente
- Use `test-deploy.html` para verificar se o deploy básico funciona
- Verifique sua conexão com internet

## 📝 Estrutura da Pasta:

```
nano-banana-deploy/
├── index.html          (arquivo principal - OBRIGATÓRIO)
├── test-deploy.html    (teste - opcional)
├── _redirects          (configuração - opcional mas recomendado)
├── netlify.toml        (configuração - opcional)
└── README.md           (este arquivo - opcional)
```

## 💡 Dicas:

1. **SEMPRE** faça upload da PASTA inteira, não de arquivos individuais
2. Teste localmente antes de fazer deploy
3. Use `test-deploy.html` se tiver problemas
4. Mantenha todos os arquivos de configuração

## 🔑 Após Deploy:

1. Configure sua API Key (OpenAI ou Gemini)
2. Teste as funcionalidades
3. Compartilhe o link!

## 📞 Suporte:

Se tiver problemas:
1. Abra F12 no navegador
2. Vá na aba "Console"
3. Tire print dos erros (se houver)
4. Verifique a aba "Network" se os CDNs estão carregando

---

**✨ Seu app está pronto para ser publicado!**
