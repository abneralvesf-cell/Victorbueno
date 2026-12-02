# Mídia Kit — Victor Bueno

Site: https://victorbueno.life

## Como atualizar (sem mexer em código)

O conteúdo do site fica em `content/site.json` e é editado pelo painel **Pages CMS**:

1. Acesse https://app.pagescms.org e entre com a conta do GitHub.
2. Escolha o repositório **Victorbueno** e abra **Mídia kit**.
3. Edite textos, números, redes, marcas, matérias, contato e fotos. Clique em **Save**.
4. Em 1 a 2 minutos o site atualiza sozinho.

Fotos enviadas pelo painel ficam na pasta `img/`.

## Últimos posts do Instagram

1. Crie uma conta grátis em https://behold.so e conecte o Instagram do Victor.
2. Crie um feed do tipo **Widget** e copie o **feed ID**.
3. No painel, cole o ID em **Últimos posts do Instagram → ID do feed do Behold**.
   Com o campo vazio, a seção não aparece no site.

## Arquivos

- `index.html`: o layout da página (lê os dados de `content/site.json`)
- `content/site.json`: todo o conteúdo
- `.pages.yml`: os campos do painel
- `img/`: fotos e logos
- `CNAME`: domínio victorbueno.life (não apagar)
