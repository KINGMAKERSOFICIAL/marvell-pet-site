# Marvell Pet: site de banho e tosa

Site de uma página da Marvell Pet (Planaltina, Goiás). O visitante dá banho em um cachorro na tela, passo a passo, vê o antes e depois real e agenda pelo WhatsApp.

## Como abrir

É HTML puro, sem instalação nem build. As imagens são carregadas por `fetch`, então abra por um servidor local:

```
python3 -m http.server 8000
```

Depois acesse http://localhost:8000. Para publicar, envie a pasta inteira para qualquer hospedagem de site estático.

## Arquivos

- `index.html`: página completa (estilos e código no mesmo arquivo)
- `s1.webp` a `s5.webp`: o Pipoca antes, molhado, com espuma, tosado e seco (`s5` é o seco antes da tosa)
- `mask.png`: recorte do cachorro usado na animação
- `chuveiro`, `sabao`, `secador`, `tesoura`, `perfume` (`.webp`): objetos que acompanham o mouse
- `antes.webp`, `depois.webp` e as demais fotos: clientes, vindas do Instagram @marvell_pet
- `marca/`: logo e foto de perfil (não usadas na página)

## Onde mudar

Tudo em `index.html`:

- WhatsApp: procure `5561993080052` e `99308-0052`
- Endereço: procure `Quadra 7`
- Horários do formulário: `HR`
- Sugestões da observação: `OB`

## Créditos das imagens

O Pipoca e os objetos foram gerados com inteligência artificial.
