# Currículo

Aplicação de gestão de currículos construída com **Next.js App Router**, **React 19**, **TypeScript** e **Tailwind CSS**.

## O que o projeto faz

- lista currículos pré-carregados e salvos no `localStorage`
- exibe detalhes de cada currículo em rota dinâmica
- permite cadastrar novo currículo por formulário com validação
- mantém o estado do menu ativo no cabeçalho
- usa componentes de layout `Header`, `Nav` e `Footer`

## Principais rotas

- `/` — página inicial do sistema
- `/sistema/paginas/curriculos` — lista de currículos
- `/sistema/paginas/curriculos/novo` — formulário de cadastro
- `/sistema/paginas/curriculos/[id]` — detalhe de currículo

## Estrutura principal

- `src/app/page.tsx` — homepage
- `src/app/layout.tsx` — layout global com `Header` e `Footer`
- `src/components/Header.tsx` — cabeçalho com menu e ícone
- `src/components/Nav.tsx` — navegação com link ativo e `focus-visible`
- `src/components/Footer.tsx` — rodapé simples e responsivo
- `src/components/forms/CurriculoForm.tsx` — formulário de cadastro com React Hook Form
- `src/schemas/curriculoSchema.ts` — validação de formulário com Yup
- `src/data/curriculos.ts` — dados iniciais de currículos

## Tecnologias

- Next.js 16 (App Router)
- React 19
- TypeScript
- Tailwind CSS
- react-hook-form
- yup
- react-icons
- sonner (toast)

## Como executar

```bash
npm install
npm run dev
```

Acesse `http://localhost:3000` e use o menu para navegar.

## Observações

- Os currículos são persistidos no `localStorage` do navegador.
- O projeto atualmente usa um formulário com validação no cliente.
- A navegação e o layout são construídos com componentes personalizados.
