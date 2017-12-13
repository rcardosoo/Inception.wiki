# RELATÓRIO TECGEO ![](globo_mini.png)
### Rafael Cardoso - Estagiário

Este documento tem por finalidade relatar a identificação de padrões de projeto com base no estudo de padrões e na  experiência adquirida no desenvolvimento de um sistema GIS passado como exercício.

# COMPORTAMENTO
## PADRÃO CHAIN OF RESPONSABILITY 

### Aplicação Prática

No desenvolvimento de uma aplicação GIS em javascript, é fácil dar a uma função ou a um arquivo blocos de código com várias responsabilidades. Por exemplo: em um mesmo arquivo ou mesma função js, alguns widgets são instanciados, alguns widgets são configurados, alguns widgets são adiconados a página entre outras funcionalidades. A proposta é separar as responsabilidades em funções ou em arquivos para buscar um desacoplamento do código e uma manutenção mais simples.

> Referência: https://brizeno.wordpress.com/2011/11/09/mao-na-massa-chain-of-responsibility/

## PADRÃO STRATEGY 

### Aplicação Prática

O padrão Strategy defini família de algoritimos, encapsula cada uma delas e torna os algortimos intercambiáveis. Por exemplo: uma função configurarWidget() executa um algoritmo dependendo da instância de widget a ser configurada. Então com o uso do Strategy existiria uma interface e estratégias predefinidas para cada widget. A inclusão de um novo widget não iria interferir em outras partes do código, apenas seria criada uma nova strategy implementando a interface. Mais uma vez um maior desacoplamento seria alcançado.

> Referência: https://brizeno.wordpress.com/2011/08/31/strategy/

# CRIAÇÃO
## PADRÃO FACTORY METHOD

### Aplicação Prática
O padrão factory method seria interessante devido a quantidade de instanciações realizadas no desenvolvimento de sistema GIS. Por exemplo: Poderia existir uma classe FactoryWidget com um método create que retornaria a instância de um novo widget dependendo do parâmetro passado. Isso iria agrupar as instanciações e gerar mais desacoplamento ao código.

> Referência: https://brizeno.wordpress.com/2011/09/17/mao-na-massa-factory-method/

# PADRÕES ARQUITETURAIS
## PADRÃO MVP

### Aplicação Prática
O padrão MVP (Model - View - Presenter) tem como finalidade separar a camada de apresentação da camada de regra de negócio. Essa sepração é necessária para desacoplamento e modularização do código. um exemplo em aplicação GIS seria: A camada view apenas com o(s) arquivo(s) HTML contendo apenas os eventos a serem executados. A camada Model com a regra de negócio, instanciação de classes, configurações, decisões e repetições.. E A camada Presenter apenas recebendo requisições e manipulando componentes da view.

> Referência: https://www.devmedia.com.br/o-padrao-mvp-model-view-presenter/3043


## Conclusão
Constatei em minha experiência que o desenvolvimento de sistemas GIS apesar do código ficar pequeno com a utilização de API, existe bastante manipulação de componentes (inclusive a criação) e pode gerar problemas em relação a manutenção devido a acoplamento e desorganização. Por isso, a busca por desacoplamento de código contribuiria muito para um melhor desenvolvimento de software na tecgeo. 
