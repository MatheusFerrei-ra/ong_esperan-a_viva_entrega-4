# 🌱 ONG Esperança Viva

Este projeto faz parte da **Experiência Prática IV**, com foco em **acessibilidade, versionamento e deploy em ambiente de produção**.  
A aplicação simula o site institucional de uma ONG, com páginas dinâmicas, formulário validado e recursos de acessibilidade conforme WCAG 2.1.

---

## 🚀 Funcionalidades

- **Single Page Application (SPA)** simulada com navegação dinâmica  
- **Validação de formulários** com alertas de inconsistência  
- **Modo de alto contraste** e **modo escuro acessível**  
- **Compatibilidade com leitores de tela**  
- **Navegação por teclado** em todos os componentes  
- **Minificação de CSS, JS e HTML** para melhor desempenho  
- **Armazenamento local (localStorage)** para salvar dados do usuário

---

## 🧩 Estrutura de Pastas

/css
└── styles.css
/js
├── app.js
├── formValidation.js
├── main.js
├── masks.js
└── storage.js
cadastro.html
index.html
projetos.html


---

## ♿ Acessibilidade (WCAG 2.1 AA)

- Contraste mínimo de 4.5:1 garantido no modo de alto contraste.  
- Estrutura semântica com `header`, `main`, `nav`, `section` e `footer`.  
- Elementos interativos com `aria-label`, `role` e `tabindex`.  
- Suporte total para navegação por teclado (`Tab`, `Enter`, `Esc`).  
- Alternância entre modo claro, escuro e alto contraste.  

---

## ⚙️ Tecnologias Utilizadas

- **HTML5**
- **CSS3**
- **JavaScript (ES6+)**
- **Git e GitHub**
- **MinifyAll (para minificação de código)**

---

## 🧠 Estrutura de Versionamento (GitFlow)

- `main`: versão estável do projeto  
- `develop`: branch de desenvolvimento  
- `feature/*`: branches de novas funcionalidades (opcional)  
- Commits com mensagens semânticas, ex:  
  - `feat: adicionar validação de formulário`
  - `fix: corrigir contraste do modo escuro`

---

## 📦 Deploy

O código está pronto para deploy em qualquer servidor web estático (GitHub Pages, Vercel ou Netlify).  
Para rodar localmente, basta abrir o arquivo `index.html` em seu navegador.

---

## 👨‍💻 Autor

**Matheus Ferreira**  
Desenvolvedor Front-end em formação  
📧 contato@esperancaviva.org  
📍 Projeto acadêmico — Experiência Prática IV — 2025

---

## 📄 Licença

Este projeto é apenas para fins educacionais e não possui fins comerciais.


