# Camisetas Bomb — E-commerce Streetwear

Aplicação web estática desenvolvida para a marca própria de vestuário **Camisetas Bomb**, com foco em vitrine de produtos, alta performance de carregamento e experiência de compra responsiva para o público streetwear.

🔗 **Site ao vivo:** [camisetasbomb.com.br](https://camisetasbomb.com.br/)

## 📌 Sobre o Projeto

Projeto de e-commerce criado e mantido para a marca **Camisetas Bomb**, estruturando a apresentação de camisetas, especificações de tecido, guias de medidas e fluxo de navegação voltado à conversão.

## 🏗️ Decisões de Arquitetura (Por que Estrutura Estática?)

Para atender às necessidades reais da operação sem adicionar complexidade desnecessária, optei por uma **arquitetura estática (HTML5, CSS3 e JavaScript puro)** em vez de uma aplicação dinâmica tradicional dependente de back-end próprio e banco de dados:

- **Performance e Velocidade:** Ao eliminar requisições contínuas a APIs externas ou servidores para renderizar o catálogo, as páginas carregam de forma imediata, reduzindo a latência e melhorando a experiência mobile e o SEO.
- **Baixa Complexidade Operacional:** A base de código é enxuta e previsível, facilitando manutenções pontuais no layout e atualizações rápidas de ofertas, preços e coleções diretamente no código.
- **Custo de Infraestrutura Próximo de Zero:** Com hospedagem estática, o único custo recorrente da operação web é o registro do domínio, tornando o projeto financeiramente sustentável e escalável para uma marca própria.

## 🚀 Funcionalidades e Implementações

- **Vitrine e Categorização:** Organização de produtos (Masculino, Feminino e Promoções) com destaque para informações técnicas das peças e tabela de medidas.
- **Interface Responsiva:** Layout adaptado para dispositivos móveis e desktops, priorizando leitura clara e navegação intuitiva.
- **Otimização de Experiência (UX/CRO):** Estruturação visual das páginas de produto para facilitar a escolha de tamanho e o caminho até a finalização da compra.
- **Integrações de Checkout:** Redirecionamento e integração simplificada com meio de pagamento (PagBank) sem necessidade de manter um back-end transacional próprio.

## 🛠️ Tecnologias e Ferramentas

- **Front-end:** HTML5, CSS3, JavaScript (ES6+)
- **Pagamentos & Apoio:** PagBank e ferramentas de apoio ao desenvolvimento

## 📂 Como Visualizar Localmente

1. Clone o repositório:
   ```bash
   git clone [https://github.com/alexsantoswork/NOME-DO-REPOSITORIO.git](https://github.com/alexsantoswork/NOME-DO-REPOSITORIO.git)