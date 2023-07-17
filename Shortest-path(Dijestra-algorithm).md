# C code to find the shortest path

#include <stdio.h>

#include <stdlib.h>

struct Graph

{

    int numVertices;
    int** adjacencyMatrix;
};

struct Graph* createGraph(int numVertices)
{

    struct Graph* graph = (struct Graph*)malloc(sizeof(struct Graph));
    graph->numVertices = numVertices;
    graph->adjacencyMatrix = (int**)malloc(numVertices * sizeof(int*));

    for (int i = 0; i < numVertices; i++)
    {
        graph->adjacencyMatrix[i] = (int*)malloc(numVertices * sizeof(int));
        for (int j = 0; j < numVertices; j++)
            graph->adjacencyMatrix[i][j] = 0;
    }

    return graph;
}

void addEdge(struct Graph* graph, int src, int dest)
{

    graph->adjacencyMatrix[src][dest] = 1;
    // Uncomment the line below for an undirected graph
    // graph->adjacencyMatrix[dest][src] = 1;
}

void DFS(struct Graph* graph, int vertex, int visited[])
{

    visited[vertex] = 1;
    printf("%d ", vertex);

    for (int i = 0; i < graph->numVertices; i++)
    {
        if (graph->adjacencyMatrix[vertex][i] && !visited[i])
        {
            DFS(graph, i, visited);
        }
    }
}

void BFS(struct Graph* graph, int startVertex)
{

    int* visited = (int*)malloc(graph->numVertices * sizeof(int));
    for (int i = 0; i < graph->numVertices; i++)
        visited[i] = 0;

    int* queue = (int*)malloc(graph->numVertices * sizeof(int));
    int front = -1;
    int rear = -1;

    visited[startVertex] = 1;
    queue[++rear] = startVertex;

    while (front != rear)
    {
        int currentVertex = queue[++front];
        printf("%d ", currentVertex);

        for (int i = 0; i < graph->numVertices; i++)
        {
            if (graph->adjacencyMatrix[currentVertex][i] && !visited[i])
            {
                visited[i] = 1;
                queue[++rear] = i;
            }
        }
    }

    free(visited);
    free(queue);
}

int main()
{

    int numVertices, numEdges;

    printf("Enter the number of vertices: ");
    scanf("%d", &numVertices);

    struct Graph* graph = createGraph(numVertices);

    printf("Enter the number of edges: ");
    scanf("%d", &numEdges);

    printf("Enter the edges (source destination):\n");
    for (int i = 0; i < numEdges; i++)
    {
        int src, dest;
        scanf("%d %d", &src, &dest);
        addEdge(graph, src, dest);
    }

    int startVertex;
    printf("Enter the starting vertex for DFS and BFS: ");
    scanf("%d", &startVertex);

    printf("DFS Traversal: ");
    int* visited = (int*)malloc(graph->numVertices * sizeof(int));
    for (int i = 0; i < graph->numVertices; i++)
        visited[i] = 0;
    DFS(graph, startVertex, visited);
    printf("\n");

    printf("BFS Traversal: ");
    BFS(graph, startVertex);
    printf("\n");

    free(visited);

    return 0;
}
