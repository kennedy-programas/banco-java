#  Banco Patria

Projeto de aprendizado desenvolvido em Java e Web (HTML, CSS e JavaScript).  
Sistema bancário com login, consulta de saldo e transferência via Pix — criado do zero enquanto aprendo programação.

---

##  Como o projeto está hoje

### Versão Terminal (Java)
Sistema rodando no terminal com login, menu interativo, saldo e Pix.

### Versão Web (HTML + CSS + JS)
Interface visual com tela de login, dashboard de saldo e histórico de transações.

---

##  Funcionalidades

- Login com usuário e senha
- Validação de acesso (acesso negado para credenciais erradas)
- Consulta de saldo
- Transferência via Pix com validação de saldo insuficiente
- Histórico de movimentações
- Interface web responsiva

---

##  Tecnologias usadas

| Tecnologia | Para que serve neste projeto |
|---|---|
| Java | Lógica do sistema no terminal (login, saldo, Pix) |
| HTML | Estrutura da página web |
| CSS | Estilização e layout visual |
| JavaScript | Lógica do sistema no navegador |

---

##  Estrutura de arquivos

```
banco-patria/
├── Banco.java       → sistema completo no terminal (Java)
├── front.html       → estrutura da página web
├── front.css        → estilos e aparência
├── front.js         → lógica do sistema no navegador
└── README.md        → este arquivo
```

---

##  Como executar

### Versão Terminal (Java)

Você precisa ter o [Java JDK](https://www.oracle.com/java/technologies/downloads/) instalado.

```bash
# Compilar
javac Banco.java

# Executar
java Banco
```

Credenciais de teste:
- Usuário: `admin`
- Senha: `1234`

### Versão Web

Sem instalação necessária. Basta abrir o arquivo `front.html` no navegador.

---

##  O que aprendi construindo este projeto

**Java:**
- Variáveis e tipos de dados (`String`, `int`, `double`, `boolean`)
- Leitura de entrada do usuário com `Scanner`
- Condicionais com `if` / `else`
- Laços de repetição com `while`
- Estrutura de uma classe e método `main`

**Web:**
- Estrutura HTML com tags, ids e classes
- Estilização com CSS (cores, bordas, layout com Flexbox)
- Lógica em JavaScript (funções, variáveis, condicionais)
- Como o JavaScript interage com o HTML via `document.getElementById()`
- Por que o `<script>` deve ficar no final do `<body>`

---

##  Próximos passos

- [ ] Adicionar múltiplos usuários
- [ ] Salvar dados em arquivo `.txt` para não perder ao fechar
- [ ] Aplicar Orientação a Objetos (criar classe `Conta`)
- [ ] Aprender SQL para guardar dados em banco de dados
- [ ] Aprender Spring Boot para criar um back-end real em Java
- [ ] Conectar front-end (React) com back-end (Spring Boot)

---

##  Autor

**Kennedy De Souza Aragão**  
Estudante de programação — aprendendo Java e desenvolvimento web.

[![GitHub](https://img.shields.io/badge/GitHub-Kennedy-green?style=flat&logo=github)](https://github.com/seu-usuario)

---

> Este projeto foi feito com o objetivo de aprender, não de ser um sistema bancário real.  
> Todo o código foi escrito e estudado por mim — os erros e acertos fazem parte do processo. 
