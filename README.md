# Posts do Instagram do Grupo Multi

Fila de carrosséis aprovados. O Make lê esta pasta e publica o post do dia.

- `agenda/AAAA-MM-DD.json`: legenda e lista de imagens do post daquela data.
- `imagens/AAAA-MM-DD/`: imagens em JPG, 1080 x 1350, na ordem do carrossel.

- `em-espera/`: posts que ainda aguardam aprovação. O Make não lê esta pasta.

- `agenda-stories/AAAA-MM-DD.json`: endereço do vídeo do Stories daquela data, publicado às 9h10.
- `stories/`: vídeos dos Stories, em MP4, 1080 x 1920.

Para cancelar um Stories, apague o arquivo da data em `agenda-stories/`.
Para cancelar um post, apague o arquivo da data em `agenda/`.
Este repositório precisa ser público, porque o Instagram só baixa imagens de endereços abertos.
Não coloque aqui dados de clientes, contratos ou senhas.
