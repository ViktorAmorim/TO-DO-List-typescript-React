# To-Do List — React + TypeScript

Aplicação web de **Lista de Tarefas (To-Do List)** desenvolvida com **React**, **TypeScript** e **Vite** para praticar os conceitos fundamentais de desenvolvimento front-end moderno.

---

## 🎯 Para que serve a aplicação?

A aplicação permite organizar e acompanhar tarefas do dia a dia em uma interface em tema escuro. Com ela, é possível:

- **Criar tarefas**: digitar a descrição no campo de entrada e adicioná-la à lista através do formulário principal.
- **Marcar e desmarcar como concluída**: alternar o status de conclusão de cada tarefa individualmente via checkbox.
- **Acompanhar o progresso**: visualizar em tempo real o total de **Tarefas criadas** e quantas foram **Concluídas** (`concluídas de criadas`).
- **Excluir tarefas**: remover itens da lista mediante confirmação do usuário (`confirm`).
- **Estado vazio informativo**: exibir uma tela de orientação (`BodyClean`) quando ainda não há tarefas cadastradas.

---

## 🛠️ O que usamos

### Tecnologias e Ferramentas
- **[React](https://react.dev/) (`^18.2.0`)** — biblioteca para construção da interface baseada em componentes e hooks (`useState`).
- **[TypeScript](https://www.typescriptlang.org/) (`^5.2.2`)** — superset tipado de JavaScript (configurado com `strict: true` no `tsconfig.json`).
- **[Vite](https://vitejs.dev/) (`^5.2.0`)** — bundler e servidor de desenvolvimento com Fast Refresh via `@vitejs/plugin-react`.
- **CSS Modules & CSS Variables** — estilização escopada por componente (`*.module.css`) integrada a variáveis globais de cores e tipografia em `src/global.css` (fonte **Inter** carregada no `index.html`).
- **[Phosphor React](https://phosphoricons.com/) (`^1.4.1`)** — biblioteca de ícones usada nos botões de criar (`PlusCircle`) e excluir (`Trash`).
- **[ESLint](https://eslint.org/) (`^8.57.0`)** — análise estática e padronização de código TypeScript e React Hooks.

> **Nota:** `date-fns` também está listado nas dependências do `package.json`, mas não está em uso nos componentes atuais da aplicação.

---

## 📚 Aprendizados

Este projeto (`01-desafios-praticando-conceitos`) consolidou na prática os seguintes conceitos:

1. **Componentização e organização de pastas**
   - Divisão da interface em componentes pequenos e com responsabilidade única: `Header`, `Input`, `Button`, `HeaderBody`, `BodyClean` e `Tasks`.
2. **Gerenciamento de estado e imutabilidade (`useState`)**
   - Atualização segura da lista de tarefas (`newTasks`) usando *spread operator* para adição, `.map()` para alternar `isChecked` e `.filter()` para remoção, sem mutar o estado diretamente.
3. **Comunicação entre componentes (Props e *Lifting State Up*)**
   - Envio de dados do componente pai (`App`) para os filhos e retorno de ações via funções de callback (`dataTask`, `onDeleteTask`, `toggleStatusTask`).
4. **Estado derivado**
   - Cálculo de `completedTaskCount` diretamente a partir de `newTasks.filter((task) => task.isChecked).length`, evitando estados duplicados ou dessincronizados.
5. **Tipagem estática com TypeScript**
   - Criação da interface `TaskInfo` (`id`, `text`, `isChecked`), tipagem de props (`InputProps`, `AlphaProps`, `TasksProps`), tipagem de eventos (`FormEvent`, `React.ChangeEvent<HTMLInputElement>`) e extensão de propriedades nativas com `InputHTMLAttributes<HTMLInputElement>`.
6. **Renderização condicional e listas**
   - Alternância entre a renderização das tarefas com `.map()` (usando `key={content.id}`) e o componente de estado vazio `BodyClean`.
7. **Estilização modular**
   - Uso de CSS Modules para evitar colisão de classes e tokens de design centralizados em `:root` (`src/global.css`).

---

## 📁 Estrutura do projeto

```text
src/
├── assets/                          # Ícones e imagens SVG (logo, prancheta, etc.)
├── componentes/
│   ├── Lista-componentes/
│   │   ├── BodyClean.tsx            # Estado vazio quando não há tarefas
│   │   ├── BodyClean.module.css
│   │   ├── HeaderBody.tsx           # Contadores de tarefas criadas e concluídas
│   │   ├── HeaderBody.module.css
│   │   ├── Tasks.tsx                # Card individual da tarefa (checkbox e exclusão)
│   │   └── Tasks.module.css
│   ├── Button.tsx                   # Botão de criação de tarefa
│   ├── Button.module.css
│   ├── Header.tsx                   # Cabeçalho com logo da aplicação
│   ├── Header.module.css
│   ├── Input.tsx                    # Campo controlado para digitar a tarefa
│   └── Input.module.css
├── App.tsx                          # Componente principal e estado das tarefas
├── App.module.css
├── global.css                       # Reset CSS, variáveis de cor e fonte padrão
└── main.tsx                         # Ponto de entrada da aplicação React
```

---

## 🚀 Como executar localmente

1. **Instale as dependências:**
   ```bash
   npm install
   ```

2. **Inicie o servidor de desenvolvimento:**
   ```bash
   npm run dev
   ```

3. **Outros scripts disponíveis (`package.json`):**
   - `npm run build` — compila o TypeScript (`tsc`) e gera o build de produção com o Vite.
   - `npm run lint` — executa o ESLint nos arquivos `.ts` e `.tsx`.
   - `npm run preview` — visualiza localmente o build gerado em `dist/`.
