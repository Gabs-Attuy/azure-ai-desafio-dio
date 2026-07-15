# Azure Speech Studio e Language Studio

Este repositório foi desenvolvido como parte do desafio da DIO com o objetivo de explorar os serviços de Inteligência Artificial da Microsoft Azure voltados para processamento de fala e linguagem natural.

## Objetivos

* Compreender o funcionamento do Azure Speech Studio.
* Conhecer os recursos oferecidos pelo Azure Language Studio.
* Entender como soluções de IA podem reconhecer fala, converter áudio em texto e analisar linguagem natural.
* Documentar os conhecimentos adquiridos durante o laboratório.

---

## Azure Speech Studio

O Azure Speech Studio é uma plataforma que permite utilizar modelos de Inteligência Artificial para processamento de voz sem a necessidade de desenvolver modelos do zero.

Entre os principais recursos estão:

* Conversão de fala em texto (Speech to Text);
* Conversão de texto em fala (Text to Speech);
* Tradução automática de fala;
* Reconhecimento de idioma;
* Avaliação de pronúncia;
* Identificação de locutores.

## Possíveis aplicações

* Assistentes virtuais;
* Chatbots com interação por voz;
* Transcrição automática de reuniões;
* Legendas em tempo real;
* Sistemas de acessibilidade.

---

## Azure Language Studio

O Azure Language Studio disponibiliza ferramentas de Processamento de Linguagem Natural (NLP) para extrair informações relevantes de textos.

Entre as funcionalidades disponíveis estão:

* Análise de sentimentos;
* Extração de frases-chave;
* Reconhecimento de entidades nomeadas;
* Detecção de idioma;
* Resumo de documentos;
* Classificação de textos;
* Respostas a perguntas.

## Exemplos de uso

* Classificação automática de chamados;
* Monitoramento de satisfação de clientes;
* Extração de informações de documentos;
* Organização de grandes volumes de texto;
* Sistemas inteligentes de busca.

---

## Experiência durante o laboratório

Durante o desenvolvimento do laboratório foi possível compreender a arquitetura dos serviços Azure AI Speech e Azure AI Language, bem como seu fluxo de utilização.

Criei um recurso Azure AI Services utilizando a assinatura Azure Free.

Durante os testes com o Azure Speech Studio, utilizei o recurso de avaliação de pronúncia em inglês. O serviço forneceu métricas detalhadas sobre precisão, fluência e completude da fala, demonstrando como essa funcionalidade pode ser utilizada para auxiliar no aprendizado de idiomas.

![Avaliação de pronúncia](images/AvaliacaoDePronuncia.png)

Esse recurso pode ser integrado a plataformas de ensino de idiomas, aplicações de acessibilidade, assistentes virtuais e sistemas de treinamento corporativo para fornecer feedback automático sobre a pronúncia dos usuários.

Já em relação ao Language Studio, ao tentar acessá-lo ocorreu o seguinte erro de autenticação:

> AADSTS500200: User account is a personal Microsoft account. Personal Microsoft accounts are not supported for this application unless explicitly invited to an organization.

![Erro de autenticação](images/ErroDeAutenticacaoMS.jpeg)

Mesmo utilizando uma assinatura Azure Free válida, o acesso ao Language Studio foi bloqueado por um erro de autenticação (AADSTS500200). O problema foi reportado ao suporte da Microsoft para investigação.

Apesar de não conseguir utilizar o serviço devido ao erro apresentado, foi possível compreender que o Azure Language Studio possui aplicações em sistemas de CRM, atendimento ao cliente, análise de sentimentos em avaliações, classificação automática de documentos e extração de informações relevantes de grandes volumes de texto.

---

## Principais aprendizados

* O Azure Speech Studio simplifica a criação de soluções baseadas em voz.
* O Azure Language Studio fornece ferramentas avançadas de Processamento de Linguagem Natural.
* Grande parte das funcionalidades pode ser utilizada sem necessidade de treinamento de modelos.
* Os serviços podem ser integrados facilmente com aplicações por meio das APIs do Azure AI.
* A autenticação e a configuração correta da assinatura e do diretório (Microsoft Entra ID) são etapas fundamentais para utilização dos serviços.

---

## Conclusão

Este laboratório permitiu compreender como os serviços de IA da Microsoft podem ser utilizados para desenvolver aplicações inteligentes voltadas ao processamento de voz e linguagem natural.

Mesmo diante de uma limitação de autenticação no Language Studio, foi possível consolidar os conceitos apresentados, conhecer os principais recursos da plataforma e entender suas possibilidades de aplicação em projetos reais.