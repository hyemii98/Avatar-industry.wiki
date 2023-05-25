Caso de Uso: Validar Cadastro

* Nome: Eduardo Blassioli Gallego
* TIA: 32088272

Validar Cadastro

***
* Ator: Funcionário
* Nome: Validar Cadastro
* Descrição: Funcionário valida qualificação do prestador de serviços
* Complexidade: Baixa
* Regras de Negócio: Não Possui
* Pré-Condições: O funcionário tem acesso ao sistema de cadastro de prestadores de serviços;
                 O prestador de serviços já está cadastrado no sistema
* Pós-Condições: O sistema registra a validação ou falta de qualificação do prestador de serviços;
                 O funcionário pode prosseguir com o agendamento do serviço, se as qualificações forem consideradas adequadas
* Ponto de Inclusão: Nenhum
* Ponto de Extensão: Notificar prestador de serviços sobre falt
a de qualificação

Fluxo Principal

***
1. O caso de uso começa quando um funcionário deseja verificar a qualificação de um prestador de serviços.
2. O funcionário acessa o sistema de cadastro de prestadores de serviços.
3. O sistema exibe uma lista de prestadores de serviços cadastrados.
4. O funcionário seleciona o prestador de serviços desejado.
5. O sistema exibe os detalhes do prestador de serviços, incluindo suas informações de qualificação, como certificados, cursos, experiência profissional, entre outros.
6. O funcionário verifica as informações de qualificação do prestador de serviços.
7. O funcionário avalia se as qualificações do prestador de serviços são adequadas para o tipo de serviço que ele deve prestar.
8. Se as qualificações forem consideradas adequadas, o funcionário registra a validação da qualificação no sistema.
9. Se as qualificações não forem consideradas adequadas, o funcionário registra a falta de qualificação no sistema e toma as medidas apropriadas, como buscar outro prestador de serviços ou solicitar que o prestador de serviços adquira a qualificação necessária.

Fluxos Alternativos

***
* No passo 6, se as informações de qualificação do prestador de serviços não estiverem disponíveis ou forem insuficientes, o funcionário pode entrar em contato com o prestador de serviços para solicitar mais detalhes ou documentos de comprovação.
* No passo 8, se o funcionário registrar a falta de qualificação, o sistema pode enviar uma notificação para o prestador de serviços informando a necessidade de adquirir a qualificação necessária.