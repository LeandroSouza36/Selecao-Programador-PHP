# Seleção Programador PHP

Solução de um desafio de processo seletivo para vaga de programador PHP.

## 📌 O desafio

Criar uma função que recebe um **ano** e retorna o **século** a que ele pertence.

| Entrada | Saída |
|---|---|
| `1900` | Século 19 |
| `2000` | Século 20 |
| `2001` | Século 21 |

## 🧠 Lógica

- Se o ano for múltiplo de 100, o século é `ano / 100` (o ano 2000 ainda pertence ao século 20).
- Caso contrário, o século é o número de centenas completas mais um.

## ▶️ Como executar

Com o PHP instalado:

```bash
php teste1.php
```

Ou coloque o arquivo na pasta `htdocs` do XAMPP e acesse `http://localhost/teste1.php`.

## 🛠️ Tecnologias

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)

---

Desenvolvido por [Leandro Souza](https://github.com/LeandroSouza36)
