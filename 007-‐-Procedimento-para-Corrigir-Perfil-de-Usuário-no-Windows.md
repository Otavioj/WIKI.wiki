# Procedimento para Corrigir Perfil de Usuário no Windows

## Objetivo
Este procedimento corrige erros em perfis de usuário carregando um perfil temporário, comum em Windows Server ou desktop, editando o Registro. Sempre faça backup do Registro antes.

Responsável: OjayS

Versão: 1.0

Data: 04/02/2026

## Pré-requisitos e Avisos
⚙️Faça backup do Registro seguindo o KB 322756 da Microsoft para evitar problemas graves.
🔧Execute como administrador e reinicie após as alterações.

## Passos para Editar o Registro
- Pressione Iniciar, digite regedit e pressione ENTER para abrir o Editor do Registro.
- Navegue até:```cmd HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList. ```
- Identifique a chave SID (inicia com S-1-5 seguido de números longos) onde ProfileImagePath corresponde ao perfil com erro.
​
## Cenário 1: Chave com .bak Existente
- Se há apenas uma chave terminando em .bak: Clique direito nela, selecione Renomear e remova .bak.
​
## Cenário 2: Duas Chaves (uma com .bak)
- Clique direito na chave sem .bak, renomeie adicionando .ba no final.
- Clique direito na chave com .bak, renomeie removendo .bak.
- Clique direito na chave agora .ba, renomeie alterando para .bak.
​
## Ajustes Finais no Registro
- Na chave sem .bak, edite RefCount (duplo clique), defina como 0 e confirme.
- Edite State na mesma chave, defina como 0 e confirme.
- Feche o regedit, reinicie o computador e faça login na conta afetada.
​
## Alternativa: Excluir Perfil Corrompido
- Clique direito em Este Computador > Propriedades > Configurações avançadas do sistema > Perfis de usuário > Selecione e Exclua.
- No regedit, delete a chave SID correspondente em ProfileList.
- Faça login para criar novo perfil.
​
## Comandos Opcionais para Gerenciamento de Usuários
- Ativar Administrador: ```cmd net user Administrador /active:yes ```
- Adicionar usuário: ```cmd net user NomeUsuario Senha /add ```
- Adicionar a grupo: ```cmd net localgroup Administradores NomeUsuario /add ```

# Referência
📖 https://learn.microsoft.com/pt-br/answers/questions/2640757/corrigir-o-perfil-de-conta-de-usu-rio