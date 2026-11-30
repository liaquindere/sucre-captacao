# Sucré · kit de captação

Página estática com o deck de investidores, cifrado no cliente (AES-256-GCM, chave derivada por PBKDF2-SHA256).
Sem a senha nada é legível. Fontes e imagens não ficam neste repositório.

Para regerar com outra senha: `node build.mjs "<senha>"` na pasta local e publicar `index.html` (raiz). Deck no ar: https://liaquindere.github.io/sucre-captacao/.
