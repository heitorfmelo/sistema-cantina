<a href="https://heitorfmelo.github.io"><img src="./assets/banner.svg" alt="Nexora Refeitório" width="100%"></a>

# Nexora Refeitório · Refeitório corporativo

![Status](https://img.shields.io/badge/Dispon%C3%ADvel-22ff88?style=for-the-badge&labelColor=0a0720)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=for-the-badge&labelColor=0a0720)
![Next.js](https://img.shields.io/badge/Next.js_16-000000?logo=nextdotjs&logoColor=white&style=for-the-badge&labelColor=0a0720)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white&style=for-the-badge&labelColor=0a0720)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white&style=for-the-badge&labelColor=0a0720)

> Repositório vitrine. O código-fonte é privado. Aqui estão as telas, o que o sistema faz e as decisões técnicas.

> Não confundir com o [GSI Refeições](https://github.com/heitorfmelo/gsi-refeicoes), que é o sistema de uma empresa de refeições para obras. O Nexora Refeitório é para o refeitório dentro da empresa.

---

## Telas

<table>
<tr><td width="50%" valign="top"><img src="docs/telas/refeitorio_terminal.jpg" alt="Terminal do refeitório: o ticket sobe na tela e sai na impressora" width="100%"><br><sub>Terminal do refeitório: o ticket sobe na tela e sai na impressora</sub></td><td width="50%" valign="top"><img src="docs/telas/refeitorio_painel.jpg" alt="Painel com refeições por dia, horários de pico, custo por setor e quem mais usou" width="100%"><br><sub>Painel com refeições por dia, horários de pico, custo por setor e quem mais usou</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/telas/refeitorio_liberacoes.jpg" alt="Liberações por refeição, dias da semana e período, com renovação em um clique" width="100%"><br><sub>Liberações por refeição, dias da semana e período, com renovação em um clique</sub></td><td width="50%" valign="top"><img src="docs/telas/refeitorio_fechamento.jpg" alt="Fechamento por departamento e centro de custo, pronto para imprimir ou salvar em PDF" width="100%"><br><sub>Fechamento por departamento e centro de custo, pronto para imprimir ou salvar em PDF</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/telas/refeitorio_previsao.jpg" alt="Gasto do mês com previsão até o último dia e movimento por horário" width="100%"><br><sub>Gasto do mês com previsão até o último dia e movimento por horário</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/telas/refeitorio_presenca.jpg" alt="Quem vem na próxima refeição: a resposta dada no terminal vira o número de pratos para preparar" width="100%"><br><sub>Quem vem na próxima refeição: a resposta dada no terminal vira o número de pratos para preparar</sub></td><td width="50%" valign="top"><img src="docs/telas/refeitorio_sobras.jpg" alt="Sobras em quilo e em reais: quanto ficou na cozinha e quanto voltou no prato" width="100%"><br><sub>Sobras em quilo e em reais: quanto ficou na cozinha e quanto voltou no prato</sub></td></tr>
<tr><td colspan="2" valign="top"><img src="docs/telas/refeitorio_diagnostico.jpg" alt="Diagnóstico: erros com código, testes do servidor e a última cópia de segurança" width="100%"><br><sub>Diagnóstico: erros com código, testes do servidor e a última cópia de segurança</sub></td></tr>
</table>

---

<a id="-case-de-sucesso--tv-atalaia"></a>

## Case de sucesso · TV Atalaia

O Nexora Refeitório nasceu dentro da TV Atalaia (Aracaju/SE), onde substituiu os vales de papel do refeitório: o colaborador se identifica no terminal pela matrícula, a refeição é liberada conforme as regras do RH e o consumo de cada setor sai pronto em relatório. A versão vendida hoje foi refeita sem nenhum dado da emissora e com a marca de cada cliente.

---

## O problema

Refeitórios dentro de empresas perdem dinheiro e tempo com vales de papel e planilhas para controlar quem comeu, o quê e por conta de qual setor. O Nexora Refeitório funciona como o caixa do refeitório e, ao mesmo tempo, como o controle financeiro do RH: cada refeição é liberada, servida e cobrada do setor certo, com o fechamento pronto.

---

## O que o sistema faz

| Módulo | Na prática |
|---|---|
| Terminal | Colaborador se identifica por matrícula e senha ou crachá; o terminal só abre no computador ativado |
| Ticket impresso | Ticket na impressora térmica (ESC/POS), por um agente pequeno que funciona mesmo com o sistema na nuvem |
| Refeições e preços | Café, almoço, lanche, jantar ou ceia, cada um com horário; valor fixo ou por quilo, com o preço de cada dia guardado |
| Regras automáticas | Fora do horário, sem liberação, cadastro inativo ou refeição repetida: o terminal recusa e explica o motivo |
| Liberações | Por refeição, dias da semana e período, para uma pessoa ou um grupo inteiro |
| Lançamento avulso | Para visitantes e prestadores, marcado com o nome de quem lançou |
| Fechamento | Total por departamento, centro de custo e tipo de refeição, por mês ou quinzena, em PDF ou planilha |
| Painel | Refeições por dia e tipo, movimento por horário para dimensionar a cozinha e custo por setor |
| Colaboradores | Cadastro com matrícula, departamento e cargo, ou importação da planilha do RH de uma vez |
| Cardápio da semana | O prato do dia aparece no terminal, com os alergênicos, e a pessoa diz se gostou sem o nome dela ficar registrado |
| Quem vem amanhã | O terminal pergunta se a pessoa vem na próxima refeição e a cozinha vê quantos pratos preparar |
| Sobras em reais | O que ficou na cozinha e o que voltou no prato, em quilo e em dinheiro |
| Terminal sem internet | Continua anotando as refeições se a rede cair e envia tudo quando ela volta; o servidor confere cada uma |
| Diagnóstico | Cada erro ganha um código e o administrador vê o que falhou, em qual tela e quantas vezes; testa o servidor na hora e copia tudo para o suporte |

Perfis: colaborador (só usa o terminal), gestor (libera o próprio departamento), auditor (consulta tudo sem alterar) e administrador.
Segurança: bloqueio após senhas erradas, senhas criptografadas e histórico de lançamentos. Licença acompanhada pela [Nexora Licenças](https://github.com/heitorfmelo/nexora-licencas).

---

## Stack

`TypeScript` • `Node.js` • `NestJS` • `Prisma` • `PostgreSQL` • `Next.js 16` • `React 19` • `Tailwind CSS` • `shadcn/ui` • `ESC/POS` (agente de impressão em Python) • `Chart.js` • `Ed25519` • `Docker Compose` • `Vitest` • `Playwright` • `axe-core` • `GitHub Actions`

---

## O comercial

<table>
<tr>
<td width="34%" valign="top"><a href="https://www.instagram.com/_nexorateam/"><img src="docs/telas/comercial.jpg" alt="Capa do comercial do Nexora Refeitório" width="100%"></a></td>
<td valign="middle">

Meio-dia, fila na porta e vale de papel. O comercial se passa dentro do refeitório e mostra o sistema em uso: a matrícula no terminal, o ticket na hora, a refeição repetida que é barrada e a sobra em quilo e em reais.

Fiz o vídeo do roteiro ao som: cenário, luz e câmera em 3D no Blender, e a tela é a do sistema funcionando, com dados fictícios.

[Assistir no Instagram @_nexorateam](https://www.instagram.com/_nexorateam/)

</td>
</tr>
</table>

## Qualidade

1.036 testes automatizados, no servidor e no navegador (computador e celular), rodados em 31/12/2026. Cada tela é aberta com cada perfil (sem login, colaborador, gestor, auditor e administrador) para conferir quem entra e quem é barrado, inclusive nos envios.

Antes de cada versão eu ataco o próprio sistema: nas 355 tentativas feitas contra os seis sistemas web da Nexora, todas foram barradas. Nenhuma biblioteca com falha conhecida (`npm audit`) e nenhuma violação de acessibilidade (`axe-core`).

### Novidades (dezembro de 2026)

- Cardápio da semana com alergênicos, opinião sobre a comida, previsão de quem vem e controle de sobras.
- Terminal que continua funcionando sem internet e entrada em duas etapas para quem quiser ligar.
- Reescrito em TypeScript, com Next.js 16, React 19, NestJS, Prisma e PostgreSQL. O visual e todas as funções foram mantidos e conferidos tela a tela.
- Tela de Diagnóstico, só para o administrador: cada erro com um código, testes do servidor na hora, telas lentas e a última cópia de segurança. Não guarda nome, IP nem o que a pessoa digitou, e some em 90 dias.
- Teste de estresse com 195 mil refeições e 2.800 pessoas cadastradas, com 600 usando ao mesmo tempo, sem nenhum erro.
- Banco desligado no meio do uso: o sistema avisa e volta sozinho em menos de um segundo.
- Cópia de segurança diária com restauração testada, e tudo sobe com `docker compose up`.
- Excluir colaborador agora é excluir de verdade: quem não tem refeições é apagado; quem tem some das listas, perde o acesso, libera a matrícula e aparece como "(excluído)" no fechamento.

---

<div align="center">

### Quer o Nexora Refeitório na sua empresa?

Implantação com a cara da sua empresa e suporte direto comigo.

<a href="https://wa.me/5579998500905?text=Ol%C3%A1%2C%20Heitor!%20Vim%20pelo%20GitHub%20(vitrine%20do%20Nexora%20Refeit%C3%B3rio)%20e%20quero%20saber%20mais%20sobre%20o%20Nexora%20Refeit%C3%B3rio."><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/whatsapp.svg" alt="Falar no WhatsApp" height="56"></a>
<a href="https://heitorfmelo.github.io"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/portfolio.svg" alt="Portfólio 3D" height="56"></a>
<a href="https://github.com/heitorfmelo"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/github.svg" alt="Todos os produtos" height="56"></a>

[Chamar no WhatsApp](https://wa.me/5579998500905?text=Ol%C3%A1%2C%20Heitor!%20Vim%20pelo%20GitHub%20(vitrine%20do%20Nexora%20Refeit%C3%B3rio)%20e%20quero%20saber%20mais%20sobre%20o%20Nexora%20Refeit%C3%B3rio.) · [Abrir o portfólio 3D](https://heitorfmelo.github.io) · [Ver todos os produtos](https://github.com/heitorfmelo)

<sub>© Nexora Team · Heitor Freitas Melo · Todos os direitos reservados. Repositório vitrine: o código-fonte não é público.</sub>

</div>
