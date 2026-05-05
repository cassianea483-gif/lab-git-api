# Piadas do Chuck Norris

Pequena página que exibe piadas do Chuck Norris usando a API pública `https://api.chucknorris.io`.

O que foi melhorado:
- Corrigido o endpoint de API para `/jokes/random`.
- Melhorada a acessibilidade (`aria-live`, `role=status`, `main` landmark).
- Removido `onclick` inline e usado `addEventListener`.
- Adicionado botão para copiar a piada para a área de transferência.
- Meta description adicionada para SEO.

Como executar localmente:

1. Abra o arquivo `index.html` no navegador (duplo clique) OU
2. Sirva com um servidor simples (recomendado para evitar limitações de CORS):

```powershell
# Windows / Powershell
python -m http.server 8000
# então abra http://localhost:8000
```

Próximos passos recomendados:
- Adicionar estilos separados em `styles.css`.
- Tratar estados de carregamento com animações.
- Internacionalização (i18n) se quiser suportar múltiplos idiomas.

Se quiser, eu aplico mais mudanças (design, testes, deploy).
