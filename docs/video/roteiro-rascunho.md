# Vídeo do rascunho: roteiro e checklist

Vídeo de **até 3 minutos**, com **os 4 aparecendo**, para o rascunho inicial do Hack Brasil (libera os créditos). Não é o vídeo final: aqui apresentamos o time, o problema, o que já funciona e o plano.

Os nomes em cada bloco são sugestão; troquem à vontade. O bloco 6 fica com o Rafael porque, como estudante de Direito, ele responde melhor sobre o projeto de lei e o papel da prefeitura.

---

## Roteiro (~2min50)

### 1. Abertura (Lucas, 15 s)

> "Oi, somos o **Habeas Code**, de Sorocaba." *(cada um diz o próprio nome)* "Estamos na trilha **Meio Ambiente** com o **CityShield**: uma ferramenta que mostra onde a cidade alaga e onde soluções verdes podem segurar essa água."

### 2. O problema (Nicollas, 45 s)

> "Em **20 de janeiro de 2024**, a chuva arrastou um carro até a Av. Juvenal de Campos, e ele ficou submerso. Não foi um caso isolado. A gente transcreveu os relatórios da Defesa Civil de 2022 e 2023: são **mais de 250 registros de alagamento e inundação em 89 ruas**.
> A **Av. Dom Aguirre** aparece **23 vezes**. A **XV de Agosto** está em **10 dos 15 relatórios**. Os mesmos lugares alagam de novo e de novo.
> E não ficou no passado: **em outubro deste ano**, a XV de Agosto e a Dom Aguirre foram **interditadas de novo** pela água."

### 3. O que falta hoje (Enzo, 25 s)

> "Sorocaba já tem mapa de suscetibilidade, do IPT e do Serviço Geológico, de 2015. Ele mostra **onde** é perigoso, mas não diz **o que fazer** em cada terreno. E a cidade já discute a ideia de cidade-esponja. Falta responder: **qual solução, e em qual lugar primeiro?**"

### 4. O que já funciona (Lucas, compartilhando a tela, 45 s)

*(mostrar a plataforma: manchas vermelhas seguindo os rios, pontos caindo em cima, quadro "O mapa acerta?"; se der tempo, o quadro de tarefas no GitHub)*

> "Nesta primeira semana, já calculamos o risco da cidade inteira. Pegamos o relevo real, com 30 metros de resolução, e simulamos para onde a água da chuva escorre. Para cada ponto, medimos quantos metros ele está acima do córrego mais próximo. Esse método se chama **HAND**.
> E testamos contra a realidade: **74% dos alagamentos registrados pela Defesa Civil caem nas áreas que o nosso mapa marca como risco alto**, que reúnem **só 12% das ruas** da cidade. É **seis vezes mais que o acaso**.
> O Parque das Águas, a Juvenal de Campos e as duas avenidas interditadas em outubro estão justamente no vermelho do mapa."

### 5. O plano (Enzo, 25 s)

> "Agora vamos cruzar esse risco com os terrenos livres do mapa aberto da cidade: estacionamentos, praças, telhados grandes. Para cada um, o CityShield vai recomendar uma solução verde, como jardim de chuva, piso permeável ou parque inundável, e estimar **quanta água ela segura, sempre com fonte**. Começamos pela Zona Norte, perto do Parque das Águas."

### 6. Para quem e fechamento (Rafael, 25 s)

> "O CityShield é para quem decide onde investir contra enchentes: a **Defesa Civil e a prefeitura**. E beneficia direto os moradores das ruas que alagam todo ano. Já existe na Câmara um projeto de lei de cidade-esponja: a gente quer mostrar **por onde começar**. Obrigado!" *(todos acenam)*

---

## Cuidados com o que falar

- O carro: **não falar idade nem número de vítimas** (os jornais divergem).
- Registros são **por rua**, não endereço exato.
- Interdições de 2026 (Band): XV de Agosto em **22/09** e **16/10**; Dom Aguirre em **16/10** (52 mm em 24 h, Defesa Civil). Falar "interditadas pela água", sem exagerar o tamanho.
- O projeto de lei foi **apresentado**, não aprovado. Atualização de 29/11/2026: o PL 280/2024 foi **arquivado** a pedido do autor em 10/12/2024; hoje vale a Lei 13.617/2026 (águas pluviais em espaços públicos). Não falar mais em "projeto de lei na Câmara"; ver `docs/perguntas-da-banca.md`, pergunta 14.
- Carta de suscetibilidade: IPT e Serviço Geológico do Brasil, **2015** (fonte em `docs/validacao.md`, seção "Comparação com a carta oficial").
- Números do bloco 2: relatórios da Defesa Civil 2022–2023 (`docs/validacao.md` e `docs/dados/ruas.geojson`). Os do bloco 4: `docs/validacao.md` (primeiro teste).
- Chuva de 16/10/2026: 52 mm das 7h de 15/10 às 7h de 16/10, medidos pela Defesa Civil ([Band](https://www.band.com.br/nacional/sp/chuva-interdicoes-sorocaba)); a notícia está em `docs/dados/noticias.csv`.
- "74% no risco alto" é sobre **2022–2023** e sobre **onde houve registro**. Se alguém perguntar, a explicação está em `docs/validacao.md`.
- Falar "vamos" para o que ainda não existe: recomendação de soluções e estimativa de volume.

---

## Checklist

### Antes (hoje à noite ou amanhã cedo)

- [ ] Mandar este roteiro no grupo e combinar quem fala cada bloco
- [ ] Combinar horário da gravação
- [ ] Cada um ler o seu bloco em voz alta uma vez, cronometrando
- [ ] **Definir como gravar.** Conta Gmail comum **não grava** no Google Meet. Opções:
  - **OBS Studio** (grátis) gravando a tela da chamada no PC de quem compartilha a tela, ou
  - **Zoom** gratuito com gravação local no computador do anfitrião
- [ ] Testar a gravação por 10 segundos antes de começar
- [ ] Nicollas aceito no time do painel do Hack Brasil (todos que aparecem precisam estar inscritos)

### Na hora

- [ ] Todos com câmera ligada, nome aparecendo, visão em **galeria**
- [ ] Lugar com luz de frente, fone de ouvido, celular no silencioso
- [ ] Abas abertas para a tela (bloco 4):
  - https://habeas-code.github.io/cityshield/mapa.html (plataforma, principal)
  - https://github.com/orgs/habeas-code/projects/1 (quadro de tarefas)
  - https://github.com/habeas-code/cityshield/blob/main/docs/validacao.md (reserva)
- [ ] Gravar **duas tomadas** e escolher a melhor
- [ ] Conferir: **até 3:00** e os 4 aparecem

### Depois

- [ ] Cortar o começo e o fim (o Clipchamp, que vem no Windows, resolve)
- [ ] Subir no YouTube como **Não listado**. Título: "CityShield – Habeas Code – Hack Brasil 2026 (rascunho)"
- [ ] Abrir o link numa **aba anônima** para conferir que abre sem login
- [ ] No painel do Hack Brasil, enviar o rascunho:
  - Trilha: **Meio Ambiente**
  - Repositório: https://github.com/habeas-code/cityshield
  - Página pública: https://habeas-code.github.io/cityshield/
  - Vídeo: link do YouTube
- [ ] Avisar no grupo que foi enviado. Os créditos chegam em **24 a 48 horas**
