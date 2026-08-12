# Sistema de credenciamento · demonstração

O aplicativo que a equipe usa na porta do evento para credenciar quem chega.

**[▶ Abrir a demonstração](https://victorhugo-alves.github.io/credenciamento-case/)** ·
**[Ler o caso](https://victorhugo-alves.github.io/casos/credenciamento.html)**

> **Base 100% gerada.** Os 420 participantes desta demonstração foram inventados, com
> nome, e-mail e telefone fictícios. Nenhuma pessoa real aparece aqui. A base de
> produção tem gente de verdade e por isso não foi copiada: o pacote saiu só do
> código, com histórico de git novo.

## O que dá para fazer

Credenciar, desfazer, editar participante, trocar a titularidade do ingresso e ver a
auditoria. **Tudo funciona de verdade**: a base vive em memória no seu navegador e
volta ao estado inicial quando você recarrega. Nada sai da sua máquina.

## Como roda sem servidor

O aplicativo real fala com uma API REST sobre Postgres. Aqui um módulo substitui
`window.fetch` e responde as rotas com uma base gerada, respeitando o contrato que o
front espera, inclusive o **delta-polling**: o app manda o estado que já tem e recebe
`unchanged` quando nada mudou, ou só as linhas alteradas. Sem honrar esse contrato a
tela abre com zero participantes.

A autenticação também é neutralizada. Não existe senha nem credencial no pacote.

## O que a base gerada reproduz

As exceções que fazem a fila travar, porque é para elas que o sistema existe:

- **1 em cada 8 comprou para outra pessoa** — nome de crachá diferente do nome da compra
- **troca de titularidade** — quem recebe o ingresso não é quem pagou
- **troca de plano** — muda o nível e o que a pessoa acessa
- **auditoria** — toda alteração registrada, com autor e horário

## Publicação

Deploy por **GitHub Actions**, a cada push na `main`.

## Autoria

Arquitetura, modelagem, tratamento da base e operação minhas. Código gerado com IA
sob minha especificação, revisão e validação.

---

**Victor Hugo** · Analista de dados · [portfólio](https://victorhugo-alves.github.io/)
