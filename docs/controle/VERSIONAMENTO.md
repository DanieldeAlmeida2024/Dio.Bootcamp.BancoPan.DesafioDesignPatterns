> **Modelagem histórica de 11/11/2026.** A execução atual de Maven, as regras de negócio e os testes aprovados estão documentados no README e em `docs/PLANO_TESTES.md`. Os estados antigos de testes neste arquivo não são resultados atuais.

# Histórico de documentos — Dio.Bootcamp.BancoPan.DesafioDesignPatterns

## Runtime das ações do CI · 17/12/2026

Checkout 7.0.1 e setup-java 6.3.0 executam em Node.js 24. O job usa Temurin 17, restaura o cache Maven pelo POM do módulo e mantém as anotações do compilador.

## Validação do retorno do ViaCEP · 11/12/2026

- O serviço valida CEP, cidade e UF antes de gravar um endereço recém-consultado e associá-lo ao cliente.
- Os cenários DP-17 e DP-18 registram os retornos rejeitados e a persistência do endereço válido. A verificação usa JUnit e Mockito.

Versão **1.0.0** · 11/11/2026 · código `ed0bf2c7f1ec2ecc9abd3d8340aee88cdcb8359f`.

| Artefato | ID | Versão |
|---|---|---|
| [Especificação](../projeto/ESPECIFICACAO.md) | PROJ-Dio.Bootcamp.BancoPan.DesafioDesignPatterns | 1.0.0 |
| [UML](../uml/README.md) | UML-Dio.Bootcamp.BancoPan.DesafioDesignPatterns | 1.0.0 |
| [Testes](../testes/PLANO_DE_TESTES.md) | TST-Dio.Bootcamp.BancoPan.DesafioDesignPatterns | 1.0.0 |

MAJOR para mudança de entidade/contrato público, MINOR para novos cenários, PATCH para edição. Atualizar documentos e anexar o SHA ao resultado dos testes.

## Reconciliação de documentação — 14/11/2026

Especificação, matriz de casos e UML preservados da branch original de 11/11, sem alterar o código e os testes já integrados à `main`. Os documentos históricos não são evidência atual de testes; consultar o plano vigente e GitHub Actions.
