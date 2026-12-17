# Central da Turma

Uma plataforma digital criada para centralizar a organização, a comunicação e o compartilhamento de conteúdos entre estudantes de uma mesma turma.

## Sobre o projeto

A rotina escolar envolve diversas informações espalhadas entre grupos de mensagens, plataformas educacionais, arquivos e conversas presenciais.

Datas de provas, trabalhos, materiais de estudo e avisos importantes nem sempre ficam organizados em um único lugar.

O **Central da Turma** surge com a proposta de reunir essas informações em um ambiente exclusivo para cada sala, facilitando a colaboração entre estudantes e a organização da vida acadêmica.

## Objetivo

Desenvolver uma plataforma que permita aos estudantes acompanhar as atividades da turma, compartilhar conhecimentos, organizar seus estudos e receber atualizações importantes em um único ambiente.

## Funcionalidades propostas

- **Calendário acadêmico:** acompanhamento de provas, trabalhos, apresentações e entregas.
- **Ranking de estudos:** registro das horas estudadas por cada aluno, incentivando uma competição saudável.
- **Notificações:** avisos sobre possíveis faltas de professores e atualizações da turma.
- **Compartilhamento de respostas:** publicação de respostas, resoluções e explicações de exercícios.
- **Biblioteca compartilhada:** centralização de PDFs, slides, resumos, exercícios e outros materiais.
- **Mural da turma:** compartilhamento de avisos e informações importantes.
- **Enquetes:** votações para decisões relacionadas a trabalhos, grupos e atividades escolares.

## Tecnologias

### Backend
- Java
- Spring Boot
- Spring Security
- Spring Data JPA
- Spring WebSocket
- JWT
- Flyway

### Frontend
- React
- TypeScript
- Tailwind CSS

### Banco de dados
- PostgreSQL

### Armazenamento
- Supabase Storage ou Cloudinary

### Ferramentas complementares
- Docker
- Swagger / OpenAPI
- Git e GitHub
- Firebase Cloud Messaging

## Arquitetura

O projeto utilizará uma arquitetura de monólito modular, mantendo o backend em uma única aplicação Spring Boot, organizada em módulos independentes.

## Estrutura de pastas

```text
central-da-turma/
│
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/centraldaturma/
│   │   │   │   ├── config/
│   │   │   │   ├── security/
│   │   │   │   ├── common/
│   │   │   │   ├── users/
│   │   │   │   ├── classrooms/
│   │   │   │   ├── calendar/
│   │   │   │   ├── materials/
│   │   │   │   ├── posts/
│   │   │   │   ├── studytracking/
│   │   │   │   ├── notifications/
│   │   │   │   └── polls/
│   │   │   │
│   │   │   └── resources/
│   │   │       ├── db/migration/
│   │   │       └── application.yml
│   │   │
│   │   └── test/
│   │
│   ├── pom.xml
│   └── Dockerfile
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── layouts/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── contexts/
│   │   ├── types/
│   │   ├── utils/
│   │   └── styles/
│   │
│   ├── package.json
│   └── Dockerfile
│
├── docs/
│   ├── architecture/
│   ├── database/
│   └── api/
│
├── docker-compose.yml
├── .gitignore
└── README.md
```

### Organização dos módulos do backend

Cada módulo poderá possuir suas próprias camadas:

- **controller:** endpoints e requisições HTTP.
- **service:** regras de negócio.
- **repository:** comunicação com o banco de dados.
- **entity:** entidades persistidas.
- **dto:** objetos de transferência de dados.
- **mapper:** conversão entre entidades e DTOs.

### Organização do frontend

- **components:** componentes reutilizáveis.
- **pages:** páginas da aplicação.
- **layouts:** estruturas visuais das páginas.
- **hooks:** hooks personalizados.
- **services:** comunicação com a API.
- **contexts:** gerenciamento de estados compartilhados.
- **types:** tipagens TypeScript.
- **utils:** funções auxiliares.
- **assets:** imagens, ícones e outros recursos.

## Pesquisa e validação

O projeto está em fase de validação da proposta, buscando compreender as principais dificuldades enfrentadas pelos estudantes na organização e comunicação escolar.

Uma das referências utilizadas é a pesquisa **TIC Educação 2024**, realizada pelo Cetic.br, que investiga o uso de tecnologias digitais no ambiente educacional brasileiro.

A proposta também será validada por meio de questionários direcionados aos estudantes.

## Etapas de desenvolvimento

1. Autenticação, cadastro e gerenciamento de turmas.
2. Calendário de provas e trabalhos.
3. Mural e compartilhamento de materiais.
4. Cronômetro e ranking de estudos.
5. Notificações e atualizações em tempo real.
6. Enquetes e melhorias gerais.

## Status do projeto

Em fase de planejamento e validação da ideia.

As funcionalidades e a estrutura apresentadas representam a proposta inicial e poderão ser ajustadas durante o desenvolvimento.

## Contribuição

Sugestões, críticas e ideias são bem-vindas. O objetivo é construir uma ferramenta que realmente faça sentido para a rotina dos estudantes.

---

**Central da Turma — Uma sala, uma comunidade, tudo organizado em um só lugar.**
