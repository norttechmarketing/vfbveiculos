# VFB Santiago Veículos

Site responsivo da VFB Santiago Veículos, com identidade visual em preto, vermelho e branco e créditos da NortTech Marketing.

## Conteúdo

- Busca por marca/modelo, preço e categoria.
- Favoritos salvos no navegador.
- Páginas individuais dos seis veículos, foto ampliável e compartilhamento.
- Simulação ilustrativa de financiamento.

## Executar localmente

Sirva a pasta `dist` na raiz de um servidor HTTP. Por exemplo, com Python instalado:

```sh
python -m http.server 8000 --directory dist
```

Abra http://localhost:8000. Não abra o HTML diretamente, pois os links usam caminhos a partir da raiz do site.

## Publicação

O site é estático, sem dependências ou etapa de compilação obrigatória. Configure `dist` como diretório público no provedor de hospedagem.

## Atualizar o estoque

Os exemplos de veículos estão em `dist/app.js`. Após editar esses registros, execute com Node.js:

```sh
node build-details.cjs
```

Esse comando recria as páginas em `dist/veiculos`. O comportamento das páginas individuais está em `dist/vehicle.js`; os estilos estão em `dist/style.css` e `dist/vehicle.css`.

## Antes de usar comercialmente

O estoque, os preços e as imagens atuais são demonstrativos. Substitua pelos dados e fotos reais e configure o WhatsApp, endereço, horários e equipamentos de cada unidade. O contato ainda não envia mensagens. A simulação financeira é ilustrativa, sem integração bancária. Fontes e imagens atuais dependem de serviços externos.
