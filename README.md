# Painel da newsletter do Eli

Página única (GitHub Pages) para acompanhar e editar os e-mails semanais da newsletter.

- Os dados vêm da planilha "orgânicos" pelo workflow n8n **[ELI] Newsletter - Painel (API)**. Usuário e senha são conferidos no n8n; este repositório não guarda nenhuma credencial.
- A página se atualiza sozinha a cada 15 s e avisa quando outra pessoa altera a mesma linha.
- Subdomínio: registro DNS `CNAME` apontando para `wesleysj.github.io` + Settings → Pages → Custom domain.
