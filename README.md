# Helm-para-gerenciar-aplica-es-no-Kubernetes
Este repositório contém os materiais e atividades desenvolvidos durante o curso de Helm da Alura, ministrado por Leonardo Sartorello. O curso aborda a utilização do Helm para gerenciar aplicações no Kubernetes, com foco em boas práticas e reutilização de código.

## 📋 Sobre o Estudo

O estudo é destinado a profissionais que desejam entender o que é o Helm e como ele pode ajudar a gerenciar configurações de aplicações no Kubernetes, utilizando boas práticas e reaproveitando códigos através de charts Helm.

### Projeto: Alura Foods
A aplicação utilizada como exemplo é o **Alura Foods**, um projeto de microsserviços em Java dividido em:
- 4 microsserviços (Gateway, Pagamentos, Pedidos e Server/Eureka)
- Banco de dados MySQL

## 🛠️ Configuração do Ambiente

### Softwares Necessários
1. **Visual Studio Code** - IDE para manipulação do projeto
2. **Docker** - Base para o cluster Kubernetes
3. **Minikube** - Criação de cluster local do Kubernetes
4. **kubectl** - Comunicação com o cluster Kubernetes
5. **Helm** - Gerenciador de pacotes do Kubernetes

### Instalação do Helm
O Helm pode ser instalado de diferentes formas:

#### macOS (Homebrew)
```bash
brew install helm
```

#### Windows (Chocolatey ou Winget)
```bash
# Chocolatey
choco install kubernetes-helm

# Winget
winget install Helm.Helm
```

#### Linux (APT)
```bash
curl https://baltocdn.com/helm/signing.asc | gpg --dearmor | sudo tee /usr/share/keyrings/helm.gpg > /dev/null
sudo apt-get install apt-transport-https --yes
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/helm.gpg] https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt-get update
sudo apt-get install helm
```

## 🚀 Iniciando o Cluster

```bash
# Iniciar Minikube com configurações otimizadas
minikube start --memory=6G --cpus=4
```

## 📚 Estrutura do Projeto

```
helm/
├── Chart.yaml           # Metadados do chart
├── values.yaml          # Valores de configuração
├── templates/           # Templates Kubernetes
│   ├── configmap.yaml   # Template do ConfigMap
│   ├── gateway.yaml     # Template do Gateway
│   ├── pagamentos.yaml  # Template do serviço de Pagamentos
│   ├── pedidos.yaml     # Template do serviço de Pedidos
│   ├── server.yaml      # Template do Server (StatefulSet)
│   ├── services.yaml    # Templates dos Services
│   └── _helpers.tpl     # Funções auxiliares
└── charts/              # Dependências (criado automaticamente)
```

## 📦 Charts e Templates

### Chart.yaml
```yaml
apiVersion: v2
name: alura-foods-app
description: Um Helm chart para fazer deploy dos micro serviços da alura foods
type: application
version: 1.0.0
appVersion: 0.0.1

dependencies:
  - name: mysql
    version: "11.1.7"
    repository: https://charts.bitnami.com/bitnami
```

### ConfigMap Template
Exemplo de template com loop para dados dinâmicos:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ .Values.configMap.name }}
data:
  {{- range $key, $value := .Values.configMap.data }}
  {{ $key }}: "{{ $value }}"
  {{- end }}
```

### Versionamento Semântico
O Helm utiliza versionamento semântico (SemVer):
- **Major**: Mudanças incompatíveis
- **Minor**: Novas funcionalidades compatíveis
- **Patch**: Correções de bugs

## 🔄 Comandos Helm Principais

```bash
# Adicionar repositório
helm repo add bitnami https://charts.bitnami.com/bitnami

# Atualizar dependências
helm dependency update

# Instalar chart
helm install alura-foods-app .

# Listar releases
helm list

# Atualizar release
helm upgrade alura-foods-app .

# Verificar status
helm status alura-foods-app

# Desinstalar
helm uninstall alura-foods-app
```

## 🎯 Conceitos Aprendidos

### 1. **O que é Helm?**
- Gerenciador de pacotes para Kubernetes
- Facilita a instalação e configuração de aplicações
- Utiliza charts para empacotar aplicações

### 2. **Componentes do Helm**
- **Charts**: Pacotes Kubernetes com configurações necessárias
- **Repository**: Local onde charts são armazenados
- **Release**: Instância de um chart implementado

### 3. **Vantagens do Helm**
- Gestão simplificada de aplicações Kubernetes
- Reutilização de charts
- Versionamento de aplicações
- Automação de deploy

### 4. **Templates Helm**
- Utilizam linguagem Go templates
- Permitem parametrização através do values.yaml
- Suportam loops e condicionais
- Centralizam configurações

## 📖 Melhores Práticas

1. **Organização de Templates**
   - Manter templates DRY (Don't Repeat Yourself)
   - Utilizar _helpers.tpl para funções comuns
   - Separar recursos por arquivos

2. **Configurações**
   - Centralizar valores em values.yaml
   - Utilizar versionamento semântico
   - Documentar parâmetros importantes

3. **Segurança**
   - Utilizar Secrets para dados sensíveis
   - Não expor senhas em arquivos de configuração
   - Utilizar recursos criados automaticamente quando possível

## 🐛 Troubleshooting

### Problemas Comuns
1. **Cluster sem memória suficiente**
   ```bash
   minikube start --memory=6G --cpus=4
   ```

2. **Erros de template**
   - Verificar indentação YAML
   - Confirmar sintaxe das chaves duplas {{ }}
   - Validar nomes das variáveis no values.yaml

3. **Dependências não atualizadas**
   ```bash
   helm dependency update
   ```

## 🤝 Contribuindo

Este repositório é para fins educacionais. Sinta-se à vontade para:
- Reportar issues encontrados
- Sugerir melhorias nos exemplos
- Compartilhar suas implementações

## 📄 Licença

Este projeto é para fins educacionais, desenvolvido como parte do curso de Helm da Imersão Santander Digital com parceria da Alura / FIAP

## 🔗 Links Úteis

- [Documentação Oficial do Helm](https://helm.sh/docs/)
- [Artifact Hub](https://artifacthub.io/)
- [Kubernetes Documentation](https://kubernetes.io/docs/home/)
- [Minikube Documentation](https://minikube.sigs.k8s.io/docs/)


*Desenvolvido como parte do curso de Helm da Alura por Leonardo Sartorello*
