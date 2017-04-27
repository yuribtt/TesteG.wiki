# How To

## Estrutura de Dados

O modelo de grafo é representado por 3 classes no Graphast: 

NodeImpl

![](https://github.com/yuribtt/hello-world/blob/master/NodeImpl.jpg)

EdgeImpl

![](https://github.com/yuribtt/hello-world/blob/master/EdgeImpl.jpg)

> Observe que *EdgeImpl* não referencia os objetos nós que a formam, mas sim os **id** dos *NodeImpl*

GraphImpl

![](https://github.com/yuribtt/hello-world/blob/master/GraphImpl.jpg)

> Observe que *GraphImpl* não referencia os objetos nós e arestas que o formam, mas sim os **id** dos *NodeImpl* e das *EdgeImpl*


## Algoritmos
Graphast oferece dois tipos de algoritmo: menor caminho(Dijkstra e A Star) e vizinhos mais próximos(KNN)

Os serviços de menor caminho estendem a classe **AbstractShortestPathService**, que por sua vez implementa a interface **ShortestPathService**. Estes serviços retornam um objeto **Path** representando o menor caminho

Os serviços de vizinhos mais próximos estendem a classe **AbstractKNNService**

### Dijkstra
Os serviços Dijkstra estendem a classe abstrata **Dijkstra**

A classe Dijkstra implementa o algoritmo de Dijkstra para menor caminho entre dois nós do grafo. O método **shortestPath** recebe um *Node* fonte, um *Node* destino, uma *Date* e retorna um *Path*. Existem mais três assinaturas para este método, em algumas os parâmetros fonte e destino podem ser do tipo *long* ou o parâmetro *Date* deixa de ser necessário

É importante atentar para o método abstrato **expandVertex**, ele é usado em **shortestPath**. A implementação deste método determinará qual variação de Dijkstra será usada. O Graphast oferece duas opções: peso constante e função linear

#### Dijkstra de Peso Constante
> É traduzido na classe **DijkstraConstantWeight** e implementa o método **expandVertex** baseado nas distâncias do grafo

#### Dijkstra com Função Linear
> É traduzido na classe **DijkstraLinearFunction** e implementa o método **expandVertex** baseado no vetor de tempos do grafo

### A Star
Os serviços A Star estendem a classe abstrata **AStar**

A classe **AStar** implementa o algoritmo A Star para menor caminho entre dois pontos no grafo. O método **shortestPath** recebe um *Node* fonte, um *Node* destino, uma *Date* e retorna um *Path*. Este método possui mais três variações de assinatura, em algumas os parâmetros fonte e destino podem ser do tipo *long* ou o parâmetro *Date* deixa de ser necessário

É importante atentar para o método abstrato **expandVertex**, ele é usado em **shortestPath**. A implementação deste método determinará qual variação de A Star será usada. O Graphast oferece duas opções: peso constante e função linear

#### A Star de Peso Constante
> É traduzido na classe **AStarConstantWeight** e implementa o método **expandVertex** baseado nas distâncias do grafo

#### A Star com Função Linear
> É traduzido na classe **AStarLinearFunction** e implementa o método **expandVertex** baseado no vetor de tempos do grafo

### KNN
A classe **AbstractKNNService** implementa métodos auxiliáres para o KNN e cabe a classe concreta implementar o método **search** para realizar a busca de vizinhos mais próximos

#### KNN
> É a traduzido na classe **KNNSearch** e implementa o método **search** com base apenas nas distâncias do grafo e retorna uma lista de **NearestNeighbor**

#### KNN com Restrições de Tempo
> É a traduzido na classe **KNNTCSearch** e implementa o método **search** com base no vetor de tempos do grafo e retorna uma lista de  **NearestNeighborTC**


## Exemplo de Uso
Este exemplo mostra como usar o Graphast para instanciar um grafo a partir de um mapa e realizar uma consulta de menor caminho

1. O mapa deve ser um arquivo de extensão *.osm.pbf*. O mapa de Mônaco será usado neste exemplo
2. O grafo é instanciado pela classe OSMImporterImpl passando como parâmetros uma *String* do local do arquivo mapa e uma *String* do local onde o grafo será arquivado
3. Se houver pontos de interesse no grafo, é possível importá-los usando a classe **POIImporter** e seu método **importerPoILists** passando como parâmetros o grafo e o arquivo contendo os pontos de interesse (no formato *.csv*)
4. Para gerar os custos usaremos a classe **CostGenerator** e seu método **generateAllSyntheticEdgesCosts** passando o grafo como parâmetro

O código abaixo ilustra os passos:

```java
public class GenerateGraphExample {

    public GraphBounds monacoExample() {
        String osmFile = this.getClass().getResource("/monaco-150112.osm.pbf").getPath();
        String graphastMonacoDir = Configuration.USER_HOME + "/graphast/test/monaco";

        GraphBounds graph = new OSMImporterImpl(osmFile, graphastMonacoDir).execute();

        POIImporter.importPoIList(graph, "src/main/resources/monaco-latest.csv");

        CostGenerator.generateAllSyntheticEdgesCosts(graph);

        return graph;
    }
}
```

Com o método para gerar um grafo de Monaco iremos, neste exemplo, instanciá-lo e realizar uma busca por menor caminho entre dois pontos utilizando o método de Dijkstra

1. Instanciar o grafo
2. Instanciar um serviço, neste caso, o **DijkstraConstantWeight**, que por sua vez estende **AbstractShortestPathService**
3. Escolher dois pontos, dando suas latitude e longitudes. Gerar um *Path* com o método **shortestPath** do serviço passando os dois pontos como parâmetro

O código abaixo ilustra os passos:

```java
public class QueryExample {

    public static void main(String[] agrs) {

        Graph graph = new GenerateGraphExample().monacoExample();

        AbstractShortestPathService service = new DijkstraConstantWeight(graph);

        Long source = graph.getNodeId(43.740174,7.424376);
        Long target = graph.getNodeId(43.735554,7.416147);
        Path shortestPath = service.shortestPath(source, target);

    }

}
```

[link deste tutorial](https://github.com/yuribtt/TesteG)
