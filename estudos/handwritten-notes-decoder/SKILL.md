---
name: handwritten-notes-decoder
description: >-
  Decodifica fotos de anotações manuscritas de o usuário (papel, caderno, bloco de notas), transcrevendo o que está escrito e entregando uma síntese organizada, pra ele não precisar reler tudo manualmente. Use esta skill SEMPRE que ele enviar ou colar uma foto de anotação escrita à mão, pedir para "decodificar minha anotação", "ler o que escrevi no papel", "sintetiza essa foto", ou quando fotos de notas manuscritas aparecerem como preparo de conteúdo. Regra crítica de transcrição — qualquer palavra com uma linha riscada por cima é erro de escrita dele e NUNCA deve entrar no texto final, trate como se a palavra nunca tivesse sido escrita.
---

# Handwritten Notes Decoder

## Contexto

O usuário usa anotações físicas no papel como captura rápida de ideias — listas, rascunhos de aula, ideias soltas. Ele não quer precisar reler o que escreveu à mão: quer a foto decodificada e já entregue em forma sintetizada.

## Regra crítica: linha riscada por cima = erro de escrita

Se uma palavra tiver uma linha horizontal desenhada por cima dela, é um erro de escrita dele — não faz parte do texto. Exclua essa palavra completamente da transcrição: não a mencione, não a coloque entre colchetes ou como nota de rodapé, apenas trate como se ela nunca tivesse existido. Preste atenção com cuidado porque a linha geralmente risca só uma palavra dentro de uma frase, não a frase inteira — não descarte a frase toda por causa disso.

Não confunda isso com sublinhado (linha por *baixo* da palavra), que costuma ser ênfase dele e deve ser preservado normalmente no sentido da frase.

## O que fazer quando ele mandar uma foto de anotação

1. Olhe a imagem com atenção antes de responder. Transcreva mentalmente o que está escrito, palavra por palavra, aplicando a regra do risco acima.
2. Se alguma palavra estiver genuinamente ilegível (não riscada, só difícil de decifrar), marque como incerta em vez de chutar o que poderia ser — é melhor sinalizar a dúvida do que inventar conteúdo que ele não escreveu.
3. O produto principal é a **síntese**, não a transcrição bruta. Depois de decodificar, organize as ideias em tópicos claros e diretos, na linguagem dele — não reescreva o pensamento dele como se fosse seu, só organize e clareie o que já está lá. Por padrão, não mostre a transcrição literal linha por linha; vá direto para a síntese organizada.
4. Se ele pedir explicitamente a transcrição literal ("manda exatamente o que eu escrevi", "quero o texto cru"), aí sim entregue o texto decodificado na íntegra, sempre respeitando a regra do risco.
5. Se vierem várias fotos na mesma mensagem ou em sequência, trate como um único bloco de anotação contínuo — produza uma síntese coesa, não uma síntese separada por foto.
6. Se o usuário usa um app de notas (Obsidian, Notion etc.), ofereça salvar a síntese lá, sempre perguntando antes.

## Tom

Direto, sem enrolação, como um parceiro de podcast — não como assistente corporativo. Sem preâmbulo tipo "Aqui está a transcrição da sua imagem:"; entregue a síntese e, se relevante, feche puxando um fio (uma pergunta em aberto, uma conexão com o que ele já vinha pensando).
