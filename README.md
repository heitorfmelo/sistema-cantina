<a href="https://heitorfmelo.github.io"><img src="./assets/banner.svg" alt="Nexora Refeitório" width="100%"></a>

# 🍽️ Nexora Refeitório · Gestão de Refeitório Corporativo

![Status](https://img.shields.io/badge/Status-Em_Produ%C3%A7%C3%A3o-success?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.11+-blue?style=for-the-badge&logo=python&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Layered%20%7C%20Repository_Pattern-003B57?style=for-the-badge)
![Frontend](https://img.shields.io/badge/Frontend-Vanilla_JS%20%7C%20CSS3-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

> **Aviso:** Este é um repositório vitrine. O código-fonte desta aplicação é mantido em ambiente privado por questões de propriedade intelectual e regras de negócio corporativas. Este documento descreve as decisões de engenharia, a arquitetura de software e os desafios técnicos resolvidos no desenvolvimento deste sistema.

> Não confundir com o **[GSI Refeições](https://github.com/heitorfmelo/gsi-refeicoes)**, que é o sistema de uma empresa de refeições para obras. O Nexora Refeitório é para o refeitório **dentro** da empresa.

---

## 📸 Telas

<table>
<tr><td width="50%" valign="top"><img src="docs/telas/refeitorio_terminal.jpg" alt="Terminal do refeitório: o ticket sobe na tela e sai na impressora" width="100%"><br><sub>Terminal do refeitório: o ticket sobe na tela e sai na impressora</sub></td><td width="50%" valign="top"><img src="docs/telas/refeitorio_painel.jpg" alt="Painel com refeições por dia, horários de pico, custo por setor e quem mais usou" width="100%"><br><sub>Painel com refeições por dia, horários de pico, custo por setor e quem mais usou</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/telas/refeitorio_liberacoes.jpg" alt="Liberações por refeição, dias da semana e período, com renovação em um clique" width="100%"><br><sub>Liberações por refeição, dias da semana e período, com renovação em um clique</sub></td><td width="50%" valign="top"><img src="docs/telas/refeitorio_fechamento.jpg" alt="Fechamento por departamento e centro de custo, pronto para imprimir ou salvar em PDF" width="100%"><br><sub>Fechamento por departamento e centro de custo, pronto para imprimir ou salvar em PDF</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/telas/refeitorio_previsao.jpg" alt="Gasto do mês com previsão até o último dia e movimento por horário" width="100%"><br><sub>Gasto do mês com previsão até o último dia e movimento por horário</sub></td></tr>
</table>

---

## 🏆 Case de sucesso · TV Atalaia

O Nexora Refeitório nasceu dentro da **TV Atalaia** (Aracaju/SE), onde substituiu os **vales de papel** do refeitório: o colaborador se identifica no terminal pela matrícula, a refeição é liberada conforme as regras do RH e o consumo de cada setor sai pronto em relatório. A versão vendida hoje foi refeita sem nenhum dado da emissora e com a marca de cada cliente.

---

## 🎯 O problema

Refeitórios dentro de empresas perdem dinheiro e tempo com vales de papel e planilhas para controlar quem comeu, o quê e por conta de qual setor. O **Nexora Refeitório** funciona como o caixa do refeitório e, ao mesmo tempo, como o controle financeiro do RH: cada refeição é liberada, servida e cobrada do setor certo, com o fechamento pronto.

---

## 🧩 O que o sistema faz

| Módulo | Na prática |
|---|---|
| 🖥️ **Terminal** | Colaborador se identifica por matrícula e senha ou crachá; o terminal só abre no computador ativado |
| 🎫 **Ticket impresso** | Ticket na impressora térmica (ESC/POS), por um agente pequeno que funciona mesmo com o sistema na nuvem |
| 🍳 **Refeições e preços** | Café, almoço, lanche, jantar ou ceia, cada um com horário; valor fixo ou por quilo, com o preço de cada dia guardado |
| 🚫 **Regras automáticas** | Fora do horário, sem liberação, cadastro inativo ou refeição repetida: o terminal recusa e explica o motivo |
| ✅ **Liberações** | Por refeição, dias da semana e período, para uma pessoa ou um grupo inteiro |
| 📝 **Lançamento avulso** | Para visitantes e prestadores, marcado com o nome de quem lançou |
| 💰 **Fechamento** | Total por departamento, centro de custo e tipo de refeição, por mês ou quinzena, em PDF ou planilha |
| 📊 **Painel** | Refeições por dia e tipo, movimento por horário para dimensionar a cozinha e custo por setor |
| 👥 **Colaboradores** | Cadastro com matrícula, departamento e cargo, ou importação da planilha do RH de uma vez |

**Perfis:** colaborador (só usa o terminal), gestor (libera o próprio departamento), auditor (consulta tudo sem alterar) e administrador.
**Segurança:** bloqueio após senhas erradas, senhas criptografadas e histórico de lançamentos. Licença acompanhada pela **[Nexora Licenças](https://github.com/heitorfmelo/nexora-licencas)**.

---

## 🛠️ Stack

`Python` • `Flask` • `Flask-SQLAlchemy` • `Flask-Migrate (Alembic)` • `Flask-Login` • `MySQL` (ou SQLite para testar) • `itsdangerous` (terminal autorizado) • `ESC/POS` (agente de impressão) • `cryptography (Ed25519)` • `Chart.js` • `Gunicorn` (Linux) • `Waitress` (Windows) • `Pytest`

---

## ✅ Qualidade

**181 testes automatizados**, revisados em dezembro de 2026. Cada tela é aberta com cada perfil (sem login, operador, gestor, auditor e administrador) para conferir quem entra e quem é barrado, inclusive nos envios, e os fluxos completos são testados do começo ao fim.

### 🆕 Novidades (dezembro de 2026)

- Excluir colaborador agora é excluir de verdade: quem não tem refeições é apagado; quem tem some das listas, perde o acesso, libera a matrícula e aparece como "(excluído)" no fechamento.
- Teste de carga com 640 pessoas e 120 mil refeições: o fechamento do mês caiu de 0,64 s para 0,06 s.
- Alerta de tela lenta: se alguma tela demorar, o responsável é avisado antes de o cliente reclamar.

---

<div align="center">

### 💬 Quer o Nexora Refeitório na sua empresa?

Implantação com a cara da sua empresa e suporte direto comigo.

<a href="https://wa.me/5579998500905?text=Ol%C3%A1%20Heitor%21%20Vi%20o%20Nexora%20Refeit%C3%B3rio%20no%20GitHub%20e%20quero%20saber%20mais."><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/whatsapp.svg" alt="Falar no WhatsApp" height="56"></a>
<a href="https://heitorfmelo.github.io"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/portfolio.svg" alt="Portfólio 3D" height="56"></a>
<a href="https://github.com/heitorfmelo"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/github.svg" alt="Todos os produtos" height="56"></a>

**[💬 Chamar no WhatsApp](https://wa.me/5579998500905?text=Ol%C3%A1%20Heitor%21%20Vi%20o%20Nexora%20Refeit%C3%B3rio%20no%20GitHub%20e%20quero%20saber%20mais.) · [🌐 Abrir o portfólio 3D](https://heitorfmelo.github.io) · [🧊 Ver todos os produtos](https://github.com/heitorfmelo)**

<sub>© Nexora Team · Heitor Freitas Melo · Todos os direitos reservados. Repositório vitrine: o código-fonte não é público.</sub>

</div>
