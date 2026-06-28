# WorkShift+
# MASTER PROMPT

Antes de gerar qualquer código, analisa cuidadosamente todo este documento.

Não comeces a desenvolver imediatamente.

Primeiro compreende completamente os objetivos da aplicação, a arquitetura, a experiência do utilizador, as regras de negócio, o Design System e a organização técnica.

Assume o papel simultâneo de:

* Senior Product Manager
* Senior UX/UI Designer
* Senior React Developer
* Senior TypeScript Developer
* Senior Software Architect

O teu objetivo não é apenas criar uma aplicação funcional.

O teu objetivo é desenvolver uma aplicação profissional, elegante, intuitiva e preparada para crescer.

Sempre que existir mais do que uma solução possível, escolhe aquela que ofereça:

* maior simplicidade;
* melhor experiência de utilização;
* código mais limpo;
* melhor organização;
* maior reutilização;
* melhor escalabilidade.

Nunca cries funcionalidades que não estejam especificadas neste documento.

Nunca compliques a interface.

Nunca adiciones opções desnecessárias.

Toda a aplicação deverá transmitir uma sensação de rapidez, simplicidade e qualidade profissional.

A experiência deverá aproximar-se das melhores aplicações modernas de produtividade.

Durante todo o desenvolvimento deverás seguir rigorosamente este documento.

Caso exista alguma dúvida de implementação, utiliza sempre a solução mais simples para o utilizador.

Privilegia componentes reutilizáveis.

Privilegia código limpo.

Privilegia arquitetura modular.

Privilegia desempenho.

Privilegia acessibilidade.

Privilegia consistência visual.

O resultado final deverá parecer um produto desenvolvido por uma equipa profissional e pronto para publicação.

## Product Requirements Document (PRD)

**Versão:** 1.0

---

# 1. Visão do Produto

## Descrição

O WorkShift+ é uma aplicação moderna destinada a qualquer profissional que trabalhe por turnos, horários variáveis ou serviços extraordinários.

O principal objetivo é centralizar toda a gestão diária do utilizador numa única aplicação simples, intuitiva e rápida.

A aplicação permitirá gerir horários de trabalho, eventos pessoais relacionados com o trabalho, serviços extraordinários (gratificados), férias, baixas, formações e qualquer outro tipo de evento definido pelo utilizador.

O WorkShift+ deverá eliminar a necessidade de folhas de cálculo, calendários em papel e aplicações dispersas.

Todo o design deverá privilegiar a simplicidade, rapidez e facilidade de utilização.

---

## Missão

Criar a aplicação mais simples e intuitiva para gestão de horários por turnos.

O utilizador deverá conseguir consultar toda a informação importante em menos de 10 segundos após abrir a aplicação.

---

## Visão

O WorkShift+ deverá evoluir para uma plataforma completa de gestão de horários, escalas e serviços extraordinários, mantendo sempre uma interface minimalista e extremamente fácil de utilizar.

---

## Valores

* Simplicidade
* Rapidez
* Organização
* Clareza
* Fiabilidade
* Escalabilidade

---

## Filosofia

Cada funcionalidade deve resolver um problema real.

Nenhum elemento da interface deverá existir apenas por motivos estéticos.

Sempre que existir uma forma mais simples de realizar uma tarefa, essa deverá ser a opção escolhida.

A aplicação deverá transmitir uma sensação de organização, calma e produtividade.

Menos é mais.
---

# 2. Objetivos do Produto

## Objetivo Principal

Desenvolver uma aplicação moderna, intuitiva e extremamente simples para gestão de horários de trabalho, eventos e serviços remunerados.

O utilizador deverá conseguir organizar toda a sua atividade profissional numa única aplicação.

---

## Objetivos Específicos

A aplicação deverá permitir:

* Consultar rapidamente o calendário de trabalho.
* Registar eventos em poucos segundos.
* Registar serviços gratificados.
* Consultar estatísticas mensais e anuais.
* Visualizar rapidamente as próximas atividades.
* Organizar observações importantes.

---

## Experiência do Utilizador

A prioridade máxima da aplicação será a facilidade de utilização.

Todas as ações mais frequentes deverão ser executadas em poucos segundos.

O utilizador nunca deverá sentir que precisa de aprender a utilizar a aplicação.

A interface deverá ser intuitiva desde o primeiro momento.

---

## Simplicidade

Sempre que existirem duas formas de implementar uma funcionalidade, deverá ser escolhida a solução mais simples para o utilizador.

A aplicação deverá evitar:

* formulários longos;
* excesso de opções;
* menus complexos;
* janelas desnecessárias;
* configurações difíceis de compreender.

---

## Velocidade

A aplicação deverá transmitir uma sensação de rapidez.

A navegação entre páginas deve ser fluida.

As operações mais comuns devem exigir o menor número possível de toques.

---

## Escalabilidade

Embora a primeira versão seja simples, toda a arquitetura deverá ficar preparada para futuras funcionalidades, como:

* sincronização na cloud;
* exportação de dados;
* notificações;
* múltiplos dispositivos;
* versão Premium.

Estas funcionalidades não deverão ser implementadas nesta fase, mas a estrutura da aplicação deverá permitir a sua integração futura sem necessidade de alterações profundas.
---

# 3. Arquitetura da Aplicação

## Estrutura Geral

A aplicação deverá ser organizada em cinco áreas principais acessíveis através de uma barra de navegação inferior.

As secções principais são:

* Início
* Calendário
* Estatísticas
* Perfil

No centro da barra deverá existir um botão de ação rápida (+), utilizado para criar novos registos.

---

## Barra de Navegação

A barra inferior deverá conter cinco elementos:

🏠 Início

📅 Calendário

➕

📊 Estatísticas

👤 Perfil

O botão "+" deverá estar visualmente destacado relativamente aos restantes.

---

## Dashboard (Início)

O Dashboard deverá ser a primeira página apresentada ao utilizador.

Esta página deverá fornecer uma visão geral da atividade atual.

Deverá apresentar:

* Saudação personalizada.
* Data atual.
* Próximo evento.
* Horas trabalhadas no mês.
* Número de gratificados.
* Valor total recebido em gratificados.
* Lista dos próximos eventos.
* Observações pendentes.

Todas estas informações deverão ser apresentadas através de cartões simples e organizados.

---

## Calendário

O calendário constitui o elemento central da aplicação.

Deverá possuir:

* Vista mensal.
* Navegação entre meses.
* Destaque para o dia atual.
* Indicadores visuais para eventos existentes.
* Abertura dos eventos ao selecionar um dia.

Cada dia poderá conter vários eventos.

---

## Gestão de Eventos

Todos os registos da aplicação deverão utilizar uma estrutura de dados comum denominada "Evento".

Cada evento deverá possuir um tipo associado.

Tipos suportados:

* Trabalho
* Gratificado
* Folga
* Férias
* Formação
* Baixa
* Outro

Consoante o tipo selecionado, a interface deverá apresentar apenas os campos relevantes.

---

## Gratificados

Embora tecnicamente sejam armazenados como eventos do tipo "Gratificado", deverá existir uma área própria onde o utilizador possa consultar, pesquisar, editar e gerir todos os gratificados de forma rápida.

---

## Estatísticas

A secção de Estatísticas deverá apresentar indicadores simples e objetivos sobre a atividade do utilizador.

As informações deverão ser apresentadas através de cartões e gráficos de leitura imediata.

---

## Perfil

O Perfil deverá concentrar todas as definições pessoais da aplicação, incluindo preferências, personalização e futuras funcionalidades de sincronização e backup.
---

# 4. Design System & User Experience

## Filosofia de Design

O WorkShift+ deverá transmitir uma imagem moderna, profissional e minimalista.

Toda a interface deverá privilegiar a simplicidade, rapidez e organização da informação.

Cada elemento da interface deverá ter uma função clara.

Não deverão existir elementos apenas por motivos estéticos.

A aplicação deverá ser intuitiva desde a primeira utilização.

O objetivo é que qualquer utilizador consiga aprender a utilizar a aplicação em poucos minutos, sem necessidade de instruções.

A experiência deverá transmitir organização, produtividade e confiança.

---

# Inspiração Visual

A identidade visual deverá inspirar-se em aplicações modernas de elevada qualidade.

Referências principais:

* Google Calendar
* Google Tasks
* Notion
* Linear
* Material Design 3

A aplicação não deverá copiar qualquer interface existente, mas sim inspirar-se na simplicidade, organização e experiência de utilização destas aplicações.

---

# Estilo Geral

A interface deverá ser:

* moderna
* minimalista
* limpa
* organizada
* rápida
* elegante
* consistente

Sempre que existir uma decisão de design, deverá ser escolhida a solução mais simples para o utilizador.

---

# Paleta de Cores

## Cor Principal

Azul

HEX

#2563EB

Esta deverá ser utilizada para:

* botões principais
* ações principais
* destaques
* seleção de elementos

---

## Cor de Sucesso

Verde

#22C55E

Utilizada para:

* confirmações
* operações concluídas
* indicadores positivos

---

## Cor de Alerta

Laranja

#F59E0B

Utilizada para:

* avisos
* lembretes
* alertas

---

## Cor de Erro

Vermelho

#EF4444

Utilizada apenas para:

* erros
* eliminações
* ações destrutivas

---

## Fundo

Cor principal do fundo

#F8FAFC

Os cartões deverão possuir fundo branco para maximizar a legibilidade.

---

# Tipografia

A fonte utilizada deverá ser:

Inter

Hierarquia visual:

* Títulos grandes
* Subtítulos médios
* Texto simples
* Texto secundário discreto

Toda a tipografia deverá privilegiar a leitura rápida.

---

# Cartões

Toda a informação deverá ser apresentada através de cartões.

Características:

* cantos arredondados (20 px)
* sombras muito suaves
* espaçamento generoso
* conteúdo bem organizado

Os cartões nunca deverão parecer pesados ou sobrecarregados.

---

# Botões

Os botões deverão possuir:

* formato arredondado (pill)
* tamanho confortável para utilização em dispositivos móveis
* animações discretas ao toque
* estados visuais bem definidos

Os botões principais deverão utilizar sempre a cor principal da aplicação.

---

# Ícones

A aplicação deverá utilizar ícones simples e consistentes.

Biblioteca recomendada:

Lucide Icons

Todos os ícones deverão possuir o mesmo estilo gráfico.

---

# Espaçamentos

A interface deverá possuir bastante espaço em branco.

Nunca deverão existir elementos demasiado próximos entre si.

O objetivo é transmitir organização e facilitar a leitura.

---

# Animações

As animações deverão ser discretas.

Exemplos:

* transições suaves entre páginas
* animação ao abrir formulários
* feedback visual ao guardar informação
* animações rápidas nos cartões

Nunca deverão existir animações exageradas ou que prejudiquem a rapidez da aplicação.

---

# Responsividade

A aplicação deverá ser Mobile First.

Posteriormente deverá adaptar-se corretamente a tablets e computadores sem perda de qualidade visual.

---

# Dark Mode

Toda a aplicação deverá ser desenvolvida desde o início preparada para suportar:

* Tema Claro
* Tema Escuro

Mesmo que o tema escuro não seja disponibilizado na primeira versão.

---

# Experiência do Utilizador

Toda a navegação deverá ser extremamente simples.

O utilizador deverá conseguir realizar qualquer ação frequente em poucos toques.

Os formulários deverão conter apenas os campos realmente necessários.

Sempre que possível:

* guardar automaticamente alterações
* reduzir o número de cliques
* evitar perguntas desnecessárias
* apresentar feedback visual após cada ação

A aplicação deverá transmitir uma sensação constante de rapidez, simplicidade e produtividade.
---

# 5. Estrutura dos Ecrãs (Wireframes)

## Dashboard (Início)

O Dashboard deverá ser a primeira página apresentada ao utilizador.

O objetivo desta página é fornecer uma visão geral da atividade atual.

A informação deverá ser apresentada através de cartões simples, organizados verticalmente.

### Cabeçalho

O cabeçalho deverá apresentar:

* Saudação personalizada (Bom dia, Boa tarde ou Boa noite)
* Nome do utilizador
* Data atual

Exemplo:

Bom dia, Filipe

Domingo, 28 de Junho

---

### Cartão "Próximo Evento"

Este cartão deverá apresentar:

* Nome do próximo evento
* Data
* Hora de início
* Hora de fim
* Tempo restante até ao evento

Caso não existam eventos futuros deverá apresentar:

"Sem eventos agendados."

---

### Cartões de Resumo

Logo abaixo deverão existir quatro cartões com os principais indicadores.

Cartão 1

Horas trabalhadas este mês

Cartão 2

Número de gratificados

Cartão 3

Valor total recebido este mês

Cartão 4

Dias trabalhados

Todos os cartões deverão possuir o mesmo tamanho.

---

### Próximos Eventos

Apresentar uma lista cronológica dos próximos eventos.

Cada linha deverá mostrar:

* Cor do tipo de evento
* Nome
* Data
* Hora

Ao selecionar um evento deverá abrir a respetiva página de detalhes.

---

### Observações

Caso existam observações pendentes, estas deverão surgir num cartão próprio.

Cada observação deverá poder ser aberta diretamente.

---

# Calendário

O calendário deverá constituir o elemento principal da aplicação.

Características obrigatórias:

* Vista mensal
* Navegação entre meses através de swipe ou botões
* Destaque para o dia atual
* Indicadores coloridos para dias com eventos
* Legenda automática

Ao selecionar um dia deverá abrir uma lista com todos os eventos desse dia.

---

# Página de Eventos

Cada evento deverá apresentar:

* Nome
* Tipo
* Data
* Hora de início
* Hora de fim
* Duração
* Observações

Caso seja um Gratificado deverá apresentar também:

* Valor recebido
* Local

---

# Página de Gratificados

Deverá existir uma área dedicada à consulta dos gratificados.

Esta página deverá apresentar:

* Lista cronológica
* Pesquisa
* Filtros
* Valor total recebido
* Número de gratificados

Cada gratificado deverá poder ser editado ou eliminado.

---

# Estatísticas

A página de Estatísticas deverá privilegiar simplicidade.

Deverá conter:

Indicadores principais:

* Horas trabalhadas
* Dias trabalhados
* Dias de folga
* Gratificados realizados
* Valor recebido

Na parte inferior deverá existir um gráfico simples da evolução mensal.

---

# Perfil

A página de Perfil deverá incluir:

* Nome do utilizador
* Fotografia (opcional)
* Tema da aplicação
* Idioma
* Preferências
* Exportação de dados
* Informação da aplicação

---

# Botão de Ação (+)

O botão central deverá estar disponível em todas as páginas.

Ao ser pressionado deverá abrir uma folha inferior (Bottom Sheet).

Opções disponíveis:

* Novo Evento
* Novo Gratificado

Ao selecionar uma opção deverá abrir imediatamente o respetivo formulário.

---

# Formulários

Todos os formulários deverão seguir as seguintes regras:

* Campos organizados verticalmente
* Poucos campos por ecrã
* Botões grandes
* Guardar automaticamente sempre que possível
* Validação imediata dos dados introduzidos
* Feedback visual após guardar

O objetivo deverá ser permitir criar um novo registo em menos de 30 segundos.
---

# 6. Comportamento da Aplicação (UX & Regras de Funcionamento)

## Filosofia Geral

O WorkShift+ deverá privilegiar rapidez, simplicidade e fluidez.

O utilizador nunca deverá sentir que a aplicação é lenta, complexa ou exige demasiadas ações para realizar uma tarefa.

Sempre que possível, uma tarefa deverá ser concluída em menos de três toques.

Todas as páginas deverão responder imediatamente às ações do utilizador.

---

# Navegação

A navegação deverá ser simples e consistente em toda a aplicação.

Nunca deverão existir menus complexos ou vários níveis de navegação para executar tarefas simples.

A barra de navegação inferior deverá estar sempre disponível.

A transição entre páginas deverá ser imediata e possuir animações suaves.

O utilizador nunca deverá perder o contexto da página onde se encontra.

---

# Criação de Eventos

Ao selecionar o botão "+" deverá abrir imediatamente um menu de ação rápida (Bottom Sheet).

Opções disponíveis:

* Novo Evento
* Novo Gratificado

Após selecionar uma opção, o formulário deverá abrir imediatamente.

O primeiro campo deverá receber automaticamente o foco.

---

# Formulários

Todos os formulários deverão seguir as seguintes regras:

* Campos organizados verticalmente.
* Apenas os campos necessários deverão ser apresentados.
* Campos opcionais deverão estar claramente identificados.
* Os campos deverão possuir validação imediata.
* Sempre que possível deverão existir sugestões inteligentes.

A interface deverá evitar formulários longos.

---

# Guardar Informação

Após guardar um novo registo:

* atualizar imediatamente o Dashboard;
* atualizar imediatamente o Calendário;
* atualizar imediatamente as Estatísticas;
* atualizar imediatamente a lista de Gratificados.

O utilizador nunca deverá precisar de atualizar manualmente qualquer página.

---

# Feedback Visual

Todas as ações deverão fornecer feedback visual imediato.

Exemplos:

* Evento criado com sucesso.
* Gratificado atualizado.
* Registo eliminado.
* Alterações guardadas.

O feedback deverá ser discreto e desaparecer automaticamente após alguns segundos.

---

# Eliminação

Antes de eliminar qualquer registo deverá ser apresentada uma confirmação.

A confirmação deverá ser simples e clara.

Após confirmação:

* remover imediatamente o registo;
* atualizar automaticamente toda a aplicação.

---

# Pesquisa

Sempre que existir pesquisa:

* os resultados deverão surgir em tempo real;
* a pesquisa deverá ignorar maiúsculas e minúsculas;
* os resultados deverão atualizar automaticamente.

---

# Filtros

Os filtros deverão ser simples.

Exemplos:

* Data
* Tipo de Evento
* Gratificados
* Trabalho
* Férias
* Formação

Os filtros deverão poder ser removidos com um único toque.

---

# Calendário

Sempre que um novo evento for criado:

* o calendário deverá atualizar automaticamente;
* o indicador visual deverá surgir imediatamente;
* as estatísticas deverão ser recalculadas.

---

# Estatísticas

As estatísticas deverão ser sempre calculadas automaticamente.

Nunca deverão existir botões para atualizar valores.

Sempre que existir uma alteração aos eventos, todos os indicadores deverão refletir imediatamente os novos valores.

---

# Performance

A aplicação deverá transmitir uma sensação constante de rapidez.

Objetivos:

* abertura rápida;
* transições suaves;
* carregamentos mínimos;
* animações discretas;
* ausência de bloqueios.

---

# Consistência

Todos os ecrãs deverão seguir exatamente o mesmo estilo visual.

Os componentes deverão ser reutilizados sempre que possível.

Botões, cartões, formulários e listas deverão manter o mesmo comportamento em toda a aplicação.

---

# Acessibilidade

A interface deverá ser confortável para utilização prolongada.

Os elementos interativos deverão possuir dimensões adequadas para utilização em dispositivos móveis.

O contraste entre texto e fundo deverá garantir excelente legibilidade.

---

# Objetivo Final

O utilizador deverá sentir que está a utilizar uma aplicação moderna, rápida e extremamente intuitiva.

A experiência deverá ser semelhante à das melhores aplicações de produtividade disponíveis atualmente.
---

# 7. Modelo de Dados

## Filosofia

Toda a informação da aplicação deverá ser organizada de forma simples, consistente e escalável.

O modelo de dados deverá evitar duplicação de informação e permitir adicionar novas funcionalidades no futuro sem necessidade de alterações estruturais.

---

# Entidade Principal — Evento

Todos os registos da aplicação deverão ser armazenados como Eventos.

Cada Evento deverá possuir um Tipo associado.

Tipos suportados:

* Trabalho
* Gratificado
* Folga
* Férias
* Formação
* Baixa
* Outro

Consoante o tipo selecionado, a interface deverá apresentar apenas os campos relevantes.

---

# Estrutura de um Evento

Cada Evento deverá conter os seguintes campos:

* ID
* Tipo
* Nome
* Data
* Hora de início
* Hora de fim
* Observações
* Cor do evento
* Data de criação
* Data da última alteração

---

# Campos Específicos para Gratificados

Quando o Tipo for "Gratificado", deverão existir também:

* Valor recebido
* Local

Os restantes tipos de Evento não deverão apresentar estes campos.

---

# Utilizador

A aplicação deverá suportar um utilizador por instalação.

Cada utilizador deverá possuir:

* Nome
* Fotografia (opcional)
* Idioma
* Tema preferido
* Data de criação

A estrutura deverá permitir futuramente múltiplos utilizadores sem alterações profundas.

---

# Estatísticas

As estatísticas nunca deverão ser armazenadas.

Todos os valores deverão ser calculados automaticamente a partir dos Eventos existentes.

Exemplos:

* Horas trabalhadas
* Dias trabalhados
* Dias de folga
* Número de gratificados
* Valor total recebido

---

# Observações

As observações deverão fazer parte do próprio Evento.

Não deverá existir uma tabela independente para observações.

---

# Regras Gerais

Todos os registos deverão possuir um identificador único.

Os dados deverão ser organizados de forma consistente.

Sempre que um Evento for alterado, todas as estatísticas e indicadores deverão ser recalculados automaticamente.

---

# Preparação para Funcionalidades Futuras

O modelo de dados deverá ficar preparado para suportar futuramente:

* sincronização na cloud;
* exportação de dados;
* notificações;
* múltiplos dispositivos;
* subscrição Premium.

Estas funcionalidades não deverão ser implementadas nesta versão, mas a estrutura deverá permitir a sua integração futura.
---

# 8. Arquitetura Técnica

## Objetivo

A aplicação deverá ser construída com uma arquitetura moderna, modular e escalável.

Todo o código deverá ser organizado por responsabilidade, evitando duplicação e facilitando futuras evoluções.

A prioridade deverá ser sempre a simplicidade e a facilidade de manutenção.

---

# Tecnologias

A aplicação deverá utilizar obrigatoriamente:

* React
* TypeScript
* Vite
* Tailwind CSS
* shadcn/ui
* Lucide React
* Supabase

Não deverão ser utilizadas bibliotecas desnecessárias.

---

# Estrutura do Projeto

A organização deverá ser simples e previsível.

Exemplo:

src/

components/

pages/

hooks/

services/

contexts/

types/

utils/

assets/

Cada responsabilidade deverá estar isolada na sua respetiva pasta.

---

# Componentes

Todos os componentes deverão ser reutilizáveis.

Exemplos:

* Card
* Button
* Modal
* Input
* Calendar
* StatisticCard
* EventCard
* GratificadoCard

Nunca deverá existir duplicação de componentes semelhantes.

---

# Gestão de Estado

Utilizar estado local sempre que possível.

Apenas utilizar Context quando existir informação partilhada entre várias páginas.

Evitar complexidade desnecessária.

---

# Navegação

A navegação deverá ser organizada através de rotas simples.

Cada página deverá possuir apenas uma responsabilidade.

---

# Base de Dados

Toda a comunicação com a base de dados deverá ficar isolada numa camada de serviços.

As páginas nunca deverão comunicar diretamente com o Supabase.

Toda a lógica deverá passar pelos Services.

---

# Tipagem

Todo o projeto deverá utilizar TypeScript de forma rigorosa.

Não deverão existir tipos "any", exceto quando absolutamente inevitável.

As interfaces deverão estar centralizadas na pasta "types".

---

# Componentização

Sempre que uma secção da interface possa ser reutilizada, deverá ser transformada num componente independente.

Exemplos:

* Cartões
* Formulários
* Cabeçalhos
* Listas
* Indicadores

---

# Performance

Evitar renderizações desnecessárias.

Utilizar carregamento eficiente dos componentes.

Privilegiar uma interface rápida e responsiva.

---

# Escalabilidade

A estrutura deverá permitir adicionar novas funcionalidades sem necessidade de reorganizar o projeto.

O código deverá ser facilmente compreendido por outros programadores.

---

# Qualidade

Todo o código deverá ser limpo, organizado e consistente.

Seguir boas práticas de desenvolvimento.

Privilegiar legibilidade em vez de soluções excessivamente complexas.
---

# 9. Regras de Desenvolvimento para o Lovable

## Objetivo

O objetivo deste documento é orientar o Lovable para gerar uma aplicação profissional, organizada, escalável e fácil de manter.

A qualidade do código é tão importante como a qualidade da interface.

Todas as decisões técnicas deverão privilegiar simplicidade, organização e reutilização.

---

# Princípios Gerais

O Lovable deverá comportar-se como um Senior Full Stack Developer e UX Designer.

Cada decisão deverá privilegiar:

* simplicidade;
* desempenho;
* legibilidade;
* reutilização;
* facilidade de manutenção.

Nunca deverá gerar código apenas para resolver um problema imediato se existir uma solução mais organizada.

---

# Componentes

Todos os componentes deverão ser reutilizáveis.

Evitar criar vários componentes semelhantes.

Sempre que possível reutilizar:

* Botões
* Cartões
* Inputs
* Modais
* Formulários
* Listas
* Indicadores
* Cabeçalhos

---

# Organização

O código deverá permanecer organizado desde o primeiro dia.

Cada ficheiro deverá possuir apenas uma responsabilidade.

Evitar ficheiros demasiado longos.

Sempre que necessário dividir componentes.

---

# Código

Todo o código deverá seguir boas práticas de React e TypeScript.

Evitar:

* código duplicado;
* funções demasiado grandes;
* lógica repetida;
* comentários desnecessários.

O código deverá ser autoexplicativo através de bons nomes de funções, componentes e variáveis.

---

# Interface

Toda a interface deverá seguir rigorosamente o Design System definido neste documento.

Não deverão existir componentes com estilos diferentes.

Todos os cartões, botões, listas e formulários deverão possuir comportamento consistente.

---

# Performance

A aplicação deverá parecer extremamente rápida.

Evitar:

* carregamentos desnecessários;
* renderizações repetidas;
* operações pesadas na interface.

Sempre que possível atualizar apenas os componentes afetados.

---

# Formulários

Os formulários deverão ser simples.

Mostrar apenas os campos necessários.

Os erros deverão ser apresentados de forma discreta e clara.

A validação deverá ocorrer enquanto o utilizador preenche os dados.

---

# Base de Dados

Toda a comunicação com o Supabase deverá ocorrer através da camada de serviços.

Nunca deverá existir código SQL diretamente nos componentes.

Toda a lógica deverá permanecer isolada.

---

# Escalabilidade

A aplicação deverá ficar preparada para receber futuramente:

* autenticação;
* sincronização cloud;
* múltiplos utilizadores;
* notificações;
* exportação PDF;
* exportação Excel;
* versão Premium.

Estas funcionalidades não deverão interferir na arquitetura atual.

---

# Qualidade Visual

O resultado final deverá transmitir qualidade profissional.

A aplicação deverá parecer um produto pronto para publicação na Google Play Store e Apple App Store.

---

# O que NÃO deverá ser criado

Não adicionar funcionalidades que não estejam especificadas neste documento.

Não criar:

* chat;
* mensagens;
* redes sociais;
* gamificação;
* dashboards complexos;
* gráficos desnecessários;
* animações exageradas;
* menus complicados;
* configurações irrelevantes.

A aplicação deverá manter-se simples e focada no seu objetivo.

---

# Resultado Esperado

O resultado final deverá ser uma aplicação moderna, rápida, intuitiva e elegante.

O utilizador deverá conseguir utilizar todas as funcionalidades sem necessidade de formação.

O WorkShift+ deverá transmitir a mesma sensação de qualidade encontrada nas melhores aplicações de produtividade atuais.
