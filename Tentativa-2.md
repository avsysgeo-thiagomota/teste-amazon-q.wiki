# Prompt 2
```
Leia atentamente a documentação localizada em:  
`C:\Users\Thiago Mota\Documents\GitHub\teste-amazon-q\src\DOCUMENTACAO_CODIGO.md`  
e também todos os arquivos de código do projeto.

---

## Objetivo
- Modernizar este monólito, convertendo-o em uma arquitetura separada em **frontend** e **backend**.

---

## Requisitos da Modernização
- **Frontend:** migrar para a versão estável mais recente do Angular com TypeScript.  
- **Backend:** migrar para Java com Spring Boot, também na versão estável mais recente.

---

## Instruções
1. Analise a estrutura atual do projeto e identifique como está organizado (módulos, dependências, camadas, etc.).
2. Proponha e use uma estratégia clara para refatorar o monólito em serviços separados (frontend e backend).
3. Indique quais partes do código devem ser migradas para o frontend Angular e quais para o backend Spring Boot, e faça essa migração.
4. Se houver dúvidas ou informações faltando para a refatoração, faça perguntas diretas para obter mais detalhes antes de propor a solução final.

---

## Importante
- Use sempre as versões estáveis mais atuais das tecnologias.  
- Seja objetivo, mas traga detalhes técnicos explicando o que está fazendo.  
- Salve todo o processo de migração em um arquivo de log.  
```
---

## Observações da Execução
Esse prompt gerou um código com maior organização, mas no final **nada funcionou**.  
Havia um monte de pequenos errinhos que precisei entender e pedir ao Amazon Q para consertar.  
Chegou um momento em que ele não conseguia mais corrigir por conta própria, e tive que resolver com ajustes manuais.  
Mesmo assim, não consegui obter uma versão funcional.  

Quanto mais específicos e maior o contexto dos cenários passados, mais difícil parece ser realizar a conversão.  
- Em cenários generalistas, ele é muito bom.  
- Em cenários complexos e não muito usuais, a exigência de correções (com a própria ferramenta de IA e ajustes manuais) aumenta bastante.

## Erros durante a conversão:
 - Ele adicionou necessidade de estar autenticado para acessar o menu de login. E não foi facil remover essa regra. Ele até tentou configurar no codigo pra que isso não acontecesse. Mas não fez direto mesmo apos o erro ter sido devidamente explicado.

- Endpoins desnecessariose que não eram necessarios para o meu projeto foram criados. Tais quais como ´api/usuarios´ que obtem todos os usuarios. É uma função que não faz sentido pra minha aplicação.

- Erro de uso de tipos em alguns pontos do codigo que trousse problema com hibernate (ORM). Ele corrigiu a maior parte disseo sozinho, mas tive que alterar em um controller que ele não corrigiu

- O frontend acessava endpoins inexistentes. Telas e codigos tiveram que ser adptados pra que rodassem adequandamente.

