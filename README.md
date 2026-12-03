# Portal Ceres para Claude

![Portal Ceres](assets/icone-ceres.png)

Plugin para clientes da consultoria e mentoria de **Ceres Meneghetti**. Ele conecta o Claude ao **Portal Ceres**, a área de membros onde cada cliente acompanha o próprio trabalho, e ensina o Claude a usar o Portal de forma proativa.

## O que o Claude passa a fazer

- Abrir a conversa com um resumo do Portal: prioridades da semana, entregas e encontros recentes, formulários pendentes e recomendações da equipe.
- Ler o plano de ação, marcar passos e mover ações quando a cliente pedir.
- Com a permissão opcional de conversas de revisão, enviar à equipe Ceres o texto confirmado pela cliente, avisar quando houver resposta e marcar as respostas apresentadas como lidas.
- Ler entregas, resumos de encontros, materiais e arquivos de texto, como guias, PRDs e skills que a equipe preparou.
- Preencher rascunhos de formulários. O envio continua com a cliente, no Portal.
- Gerar um link temporário, válido por 10 minutos, para baixar um arquivo e usá-lo no computador da cliente, sempre com a confirmação dela.

## Como funciona

O plugin tem duas partes:

- a skill `portal-ceres`, com as orientações de uso;
- o conector remoto `https://membros.ceresmeneghetti.com.br/mcp`.

**Autorização.** A cliente entra com a própria conta do Portal e autoriza a conexão. O acesso segue o plano dela: termina quando o plano acaba ou quando ela desconecta em **Minha conta**.

**Dados.** O plugin só lê e altera dados da ficha da própria cliente no Portal. Não envia dados a outros serviços, não executa programas por conta própria e não usa credenciais do computador.

**Suporte.** Equipe Ceres, pelo e-mail contato@ceresmeneghetti.com.br.

- [Documentação](https://assistente.ceresmeneghetti.com.br)
- [Suporte](https://assistente.ceresmeneghetti.com.br/suporte)
- [Política de privacidade](https://assistente.ceresmeneghetti.com.br/privacidade)
- [Termos de uso](https://assistente.ceresmeneghetti.com.br/termos)

## Licença

MIT. Veja [LICENSE](LICENSE).
