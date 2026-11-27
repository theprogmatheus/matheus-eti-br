# matheus.eti.br

Portfólio em HTML e CSS, servido por Nginx. Não tem JavaScript próprio, etapa de build nem recursos carregados de outros sites.

```
site/         tudo o que vai ao ar
Dockerfile    imagem com Nginx
nginx.conf    cache, compressão, cabeçalhos de segurança e página 404
```

## Testar no seu computador

```bash
docker build -t matheus-site .
docker run --rm -p 8080:80 matheus-site
```

Abra http://localhost:8080.

## 1. Criar o recurso no Coolify (ainda sem o domínio principal)

1. Envie o conteúdo desta pasta para um repositório Git (o `Dockerfile` deve ficar na raiz).
2. No Coolify, crie um recurso a partir do repositório e escolha o build pack **Dockerfile** (em versões mais novas: *General > Build pipeline > Build strategy*).
3. Confira: *Base Directory* `/`, *Dockerfile Location* `/Dockerfile` e *Ports Exposes* `80`.
4. Faça o primeiro deploy usando o domínio temporário gerado pelo Coolify, se houver, e confira a página.

## 2. Liberar a raiz do domínio

Hoje `https://matheus.eti.br/` redireciona para `/theprog-editor/`. Antes de apontar o domínio para este site:

1. **Anote a configuração atual do editor** (domínios, opções de proxy e redirecionamentos), para poder desfazer.
2. **Descubra de onde vem o redirecionamento.** Verifique o campo de domínios e redirecionamentos no Coolify, o `nginx.conf` ou o `index.html` do próprio editor e as regras do Cloudflare (*Redirect Rules* e *Page Rules*).
3. No recurso do editor, troque o domínio `https://matheus.eti.br` por `https://matheus.eti.br/theprog-editor`.
4. **Atenção ao prefixo do caminho.** Por padrão, o Coolify remove `/theprog-editor` antes de entregar a requisição à aplicação. Se o contêiner do editor serve os arquivos dentro de `/theprog-editor/` (é o que o redirecionamento atual sugere, mas confirme), use *Advanced > Proxy > Path prefixes > Keep paths as-is*. Sem isso, o editor pode retornar 404 ou entrar em um ciclo de redirecionamentos.
5. Se o redirecionamento for uma regra do Cloudflare, desative-a. Se estiver no Nginx do editor, ele pode continuar lá desde que a raiz não chegue mais a esse contêiner.
6. Faça um novo deploy do editor.
7. No recurso deste site, defina o domínio `https://matheus.eti.br` e faça o deploy.

Referência: [domínios no Coolify](https://coolify.io/docs/core/networking/domains).

## 3. Conferir

Use uma janela anônima:

- [ ] `https://matheus.eti.br/` mostra o portfólio.
- [ ] `https://matheus.eti.br/theprog-editor/` abre o editor, e **Compilar & Executar** funciona com o exemplo em C.
- [ ] Um endereço inexistente, como `/teste`, mostra a página 404.
- [ ] O link do War abre normalmente.

Se a janela anônima funcionar, mas a normal continuar redirecionando, provavelmente é cache do navegador (comum quando o redirecionamento era permanente): limpe os dados do site. Se persistir, verifique o *service worker* do editor. No Cloudflare, use *Purge Cache* depois da troca.

Para voltar atrás, retire o domínio deste recurso, restaure a configuração anotada do editor e faça o deploy dele de novo.

## Alterar o conteúdo

- Os textos ficam em `site/index.html` e o visual em `site/assets/style.css`.
- Imagens e fonte ficam em cache por 7 dias. Ao trocar uma imagem, use um nome de arquivo novo e atualize o HTML.
- A foto também aparece em `site/assets/img/og.png`, a prévia exibida quando o link é compartilhado.
- A política de segurança (`Content-Security-Policy`, em `nginx.conf`) só permite arquivos do próprio domínio. Se adicionar um serviço externo, como um analytics, libere o endereço dele ali.

A fonte Source Sans 3 é distribuída sob a SIL Open Font License (`site/assets/fonts/OFL.txt`).
