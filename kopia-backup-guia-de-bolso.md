# Kopia — Guia de Bolso (CLI)

> Referência rápida para backup, retenção, verificação e restauração com Kopia.  
> Os exemplos usam a CLI `kopia`. Confirme a versão instalada com `kopia --version` e consulte `kopia <comando> --help` antes de aplicar em produção.

## 1. Conceitos essenciais

- **Repository:** armazenamento onde os dados e metadados dos snapshots são guardados. O conteúdo é criptografado com a senha do repositório.
- **Snapshot:** ponto no tempo de arquivos e diretórios protegidos.
- **Policy:** define frequência, retenção, compressão e exclusões.
- **Maintenance:** tarefas que mantêm o repositório eficiente e removem dados não mais referenciados.

**Atenção:** perder a senha do repositório pode tornar os backups irrecuperáveis. Armazene-a em um cofre de senhas e mantenha uma cópia segura dos procedimentos de recuperação.

## 2. Instalação e versão

Consulte os pacotes oficiais para Windows, macOS e Linux:

- https://kopia.io/docs/installation/

```bash
# Conferir versão e ajuda
kopia --version
kopia --help

# Ajuda de um subcomando
kopia repository --help
kopia snapshot --help
kopia policy --help
```

## 3. Repositório local (laboratório)

```bash
# Criar diretório de destino do repositório
mkdir -p /srv/kopia-repository

# Criar repositório local; a CLI solicitará a senha
kopia repository create filesystem --path=/srv/kopia-repository

# Conferir conexão e status
kopia repository status
```

> Use um repositório de laboratório para testar políticas, exclusões e restaurações. Para produção, avalie armazenamento remoto, credenciais dedicadas, criptografia, disponibilidade e estratégia de recuperação.

## 4. Backblaze B2

Crie previamente um bucket e uma Application Key no painel do Backblaze. Conceda somente as permissões necessárias ao bucket de backup.

```bash
# Criar repositório B2 (a CLI solicitará a senha do repositório)
kopia repository create b2 \
  --bucket=NOME_DO_BUCKET \
  --key-id=SEU_KEY_ID \
  --key=SUA_APPLICATION_KEY

# Consultar conexão
kopia repository status
```

Para conectar-se a um repositório B2 já existente, use a forma correspondente:

```bash
kopia repository connect b2 --help
```

> Os parâmetros exatos podem variar conforme a versão. Não coloque senha do repositório, Application Key ou tokens diretamente em scripts, histórico de shell ou repositórios Git. Prefira os mecanismos seguros de credenciais suportados pela instalação.

## 5. Conectar a um repositório existente

```bash
# Ver opções de conexão disponíveis
kopia repository connect --help

# Exemplos de conexão conforme o backend
kopia repository connect filesystem --help
kopia repository connect b2 --help
```

A conexão exige os dados do backend e a senha do repositório. Não tente criar um segundo repositório sobre o mesmo destino sem entender o estado atual.

## 6. Snapshots

```bash
# Criar snapshot de um diretório
kopia snapshot create /dados/cliente

# Criar snapshot com descrição
kopia snapshot create /dados/cliente --description="Backup antes da manutenção"

# Listar snapshots do usuário/host atual
kopia snapshot list

# Listar snapshots de um caminho
kopia snapshot list /dados/cliente

# Ver detalhes de um snapshot
kopia snapshot show ID_DO_SNAPSHOT
```

> O ID e a sintaxe de detalhes podem variar conforme a versão. Use `kopia snapshot --help` para confirmar os subcomandos disponíveis.

## 7. Políticas: frequência e retenção

```bash
# Listar políticas
kopia policy list

# Mostrar política global
kopia policy show --global

# Mostrar política de um caminho
kopia policy show /dados/cliente

# Definir política para um caminho
kopia policy set /dados/cliente

# Ajuda das opções de política
kopia policy set --help
```

A política pode controlar, entre outros itens:

- Frequência e horários dos snapshots.
- Retenção de snapshots horários, diários, semanais, mensais e anuais.
- Exclusões de arquivos e diretórios.
- Compressão.
- Regras de leitura e paralelismo.

> Revise a política exibida após a alteração. Não presuma que uma política configurada para um caminho se aplica automaticamente a todos os usuários, hosts ou diretórios.

## 8. Estimar um backup

```bash
# Consultar opções
kopia snapshot estimate --help

# Estimar o snapshot de um caminho
kopia snapshot estimate /dados/cliente
```

A estimativa ajuda a prever volume e duração, mas não substitui o monitoramento do primeiro backup nem a análise de alterações futuras.

## 9. Restaurar arquivos e diretórios

```bash
# Consultar snapshots disponíveis
kopia snapshot list /dados/cliente

# Consultar ajuda de restauração
kopia snapshot restore --help

# Restaurar um snapshot para outro diretório
kopia snapshot restore ID_DO_SNAPSHOT /restore/cliente
```

> Confirme a sintaxe com `kopia snapshot restore --help` na versão instalada. Restaure primeiro para um diretório alternativo; valide permissões, integridade e conteúdo antes de sobrescrever dados de produção.

## 10. Verificação de integridade

```bash
# Consultar opções
kopia snapshot verify --help

# Verificação estrutural de um snapshot
kopia snapshot verify ID_DO_SNAPSHOT

# Exemplo de verificação de conteúdo de arquivos
kopia snapshot verify --verify-files-percent=1

# Teste mais abrangente (pode consumir banda, I/O e tempo)
kopia snapshot verify --verify-files-percent=100
```

A verificação estrutural não equivale necessariamente a baixar, descriptografar e descomprimir todos os arquivos. A opção `--verify-files-percent` permite testar conteúdo de uma amostra ou de todos os arquivos, conforme a documentação da versão.

**Prática recomendada:** planeje verificações periódicas e testes reais de restauração. Monitore duração, erros, tráfego e impacto no armazenamento.

## 11. Expiração e retenção

```bash
# Consultar ajuda de expiração
kopia snapshot expire --help

# Aplicar expiração conforme políticas
kopia snapshot expire
```

> A expiração respeita políticas e regras de retenção, mas pode tornar versões antigas indisponíveis. Revise `kopia snapshot list` e a política antes de executar. Não use comandos de exclusão para “liberar espaço” sem compreender o efeito sobre a recuperação.

## 12. Manutenção do repositório

```bash
# Ver informações do responsável pela manutenção
kopia maintenance info

# Consultar comandos e opções de manutenção
kopia maintenance --help

# Verificar status do repositório
kopia repository status
```

O Kopia executa manutenção automática em condições normais. Operações completas podem envolver coleta de lixo e compactação; não as execute simultaneamente em múltiplos clientes que compartilham o mesmo repositório sem seguir as orientações oficiais.

## 13. Logs e diagnóstico

```bash
# Ajuda geral e versão
kopia --help
kopia --version

# Status do repositório
kopia repository status

# Diagnóstico de snapshots
kopia snapshot list
kopia snapshot verify --help

# Ajuda para comandos específicos
kopia repository --help
kopia policy --help
kopia maintenance --help
```

Ao investigar falhas, registre:

- Versão do Kopia e sistema operacional.
- Backend e estado da conexão.
- Horário da execução e código de saída.
- Mensagem de erro completa, removendo credenciais e dados sensíveis.
- Espaço livre, conectividade, limites de API e permissões do destino.

## 14. Automação e monitoramento

Para automatizar backups em clientes:

1. Configure políticas de snapshot no Kopia.
2. Use o agendamento nativo da policy ou o agendador do sistema, conforme o desenho adotado.
3. Evite criar agendamentos duplicados para o mesmo caminho.
4. Capture código de saída e logs.
5. Monitore a data/hora do último snapshot bem-sucedido.
6. Gere alerta quando o backup não ocorrer dentro da janela esperada.
7. Faça testes de restauração recorrentes.

> Não considere o serviço saudável apenas porque o processo está em execução. Acompanhe o resultado do snapshot, a idade do último backup e a capacidade de restaurar.

## 15. Checklist de operação

- [ ] Repositório conectado e acessível.
- [ ] Senha do repositório armazenada com segurança.
- [ ] Credenciais do backend limitadas ao bucket necessário.
- [ ] Política aplicada ao caminho correto.
- [ ] Exclusões revisadas para evitar omissão de dados importantes.
- [ ] Snapshot recente concluído sem erro.
- [ ] Retenção coerente com o objetivo de recuperação.
- [ ] Verificação periódica planejada.
- [ ] Restauração de teste executada e documentada.
- [ ] Alertas de falha e atraso configurados.
- [ ] Backups e logs protegidos contra acesso indevido.

## 16. Referências oficiais

- [Kopia — Documentation](https://kopia.io/docs/)
- [Installation](https://kopia.io/docs/installation/)
- [Getting Started](https://kopia.io/docs/getting-started/)
- [Repositories](https://kopia.io/docs/repositories/)
- [Common CLI Commands](https://kopia.io/docs/reference/command-line/common/)
- [Snapshot Create](https://kopia.io/docs/reference/command-line/common/snapshot-create/)
- [Snapshot Verify](https://kopia.io/docs/reference/command-line/common/snapshot-verify/)
- [Maintenance](https://kopia.io/docs/advanced/maintenance/)
- [Consistency and Repair](https://kopia.io/docs/advanced/consistency/)
