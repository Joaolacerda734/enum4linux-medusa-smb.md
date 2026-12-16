# Laboratório: Enumeração SMB e Teste de Senhas Fracas

**Ambiente:** Laboratório isolado - Kali Linux + Metasploitable 2
**Serviço testado:** SMB / Samba
**Objetivo do estudo:** Entender como um atacante enumera informações e por que senhas fracas são perigosas

## Ferramentas usadas
- **enum4linux:** para enumerar usuários, grupos e compartilhamentos do SMB
- **medusa:** para testar senhas fracas em laboratório isolado

## O que foi feito no laboratório

Em ambiente controlado, feito de propósito para estudo:

1. Foi feita uma enumeração do serviço SMB para descobrir informações do sistema, como nome do servidor, grupo de trabalho, usuários, grupos e compartilhamentos.
2. Depois foi feito um teste de senhas fracas usando listas de usuários e senhas comuns de laboratório.
3. O teste mostrou que contas com senhas fracas ou padrão podem ser descobertas.

## O que eu aprendi

- A enumeração revela muitas informações mesmo sem senha, como usuários e compartilhamentos
- Senhas fracas e padrão são as primeiras testadas e caem muito rápido
- O Metasploitable é um sistema feito de propósito para ser vulnerável, por isso o teste funcionou
- Na vida real, isso seria invasão. Aqui foi só estudo em laboratório isolado

## Como se defender na vida real

1. Nunca usar senha padrão ou senha fraca
2. Usar senha longa e única para cada serviço
3. Desativar acesso anônimo / nulo no SMB
4. Limitar quem pode ver usuários, grupos e compartilhamentos
5. Manter o Samba / Windows atualizado
6. Ativar bloqueio após várias tentativas erradas e monitorar os logs
7. Ativar autenticação de dois fatores quando possível

## Conclusão

Esse laboratório serviu para mostrar na prática como a enumeração + senha fraca abre a porta para um ataque, e por que boas práticas de segurança são tão importantes, em um ambiente isolado e feito para estudo.
