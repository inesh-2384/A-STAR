<h1>ExpNo 4 : Implement A* search algorithm for a Graph</h1> 

<H3>Aim:</H3>
<p>To ImplementA * Search algorithm for a Graph using Python 3.</p>
<H3>Algorithm:</H3>

``````
// A* Search Algorithm
1.  Initialize the open list
2.  Initialize the closed list
    put the starting node on the open 
    list (you can leave its f at zero)

3.  while the open list is not empty
    a) find the node with the least f on 
       the open list, call it "q"

    b) pop q off the open list
  
    c) generate q's 8 successors and set their 
       parents to q
   
    d) for each successor
        i) if successor is the goal, stop search
        
        ii) else, compute both g and h for successor
          successor.g = q.g + distance between 
                              successor and q
          successor.h = distance from goal to 
          successor (This can be done using many 
          ways, we will discuss three heuristics- 
          Manhattan, Diagonal and Euclidean 
          Heuristics)
          
          successor.f = successor.g + successor.h

        iii) if a node with the same position as 
            successor is in the OPEN list which has a 
           lower f than successor, skip this successor

        iV) if a node with the same position as 
            successor  is in the CLOSED list which has
            a lower f than successor, skip this successor
            otherwise, add  the node to the open list
     end (for loop)
  
    e) push q on the closed list
    end (while loop)

``````
# Program:
print(heuristic)

# Draw Original Graph
plt.figure(figsize=(8, 6))

pos = nx.spring_layout(G, seed=20)

nx.draw_networkx_nodes(G, pos, node_color="skyblue", node_size=1800)
nx.draw_networkx_labels(G, pos, font_size=12, font_weight="bold")
nx.draw_networkx_edges(G, pos, width=2)

edge_labels = nx.get_edge_attributes(G, 'weight')
nx.draw_networkx_edge_labels(G, pos, edge_labels=edge_labels)

plt.title("Original Graph")
plt.axis("off")
plt.show()

start = input("\nEnter Start Node: ")
goal = input("Enter Goal Node: ")

if start not in graph:
    print("Invalid Start Node!")

elif goal not in graph:
    print("Invalid Goal Node!")

else:
    shortest_path = a_star(graph, heuristic, start, goal)

    if shortest_path:
        # Highlight Shortest Path
        path_edges = []

        for i in range(len(shortest_path) - 1):
            path_edges.append((shortest_path[i], shortest_path[i + 1]))

        plt.figure(figsize=(8, 6))

        nx.draw_networkx_nodes(G, pos, node_color="skyblue", node_size=1800)
        nx.draw_networkx_labels(G, pos, font_size=12, font_weight="bold")

        # Draw All Edges
        nx.draw_networkx_edges(G, pos, edge_color="gray", width=2)

        # Highlight Shortest Path
        nx.draw_networkx_edges(
            G, pos,
            edgelist=path_edges,
            edge_color="red",
            width=4
        )

        nx.draw_networkx_edge_labels(G, pos, edge_labels=edge_labels)

        plt.title("Shortest Path Highlighted (Red)")
        plt.axis("off")
        plt.show()
```

<hr>
<h2>Sample Graph I</h2>
<hr>

![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/b1377c3f-011a-4c0f-a843-516842ae056a)

<hr>
<h2>Sample Input</h2>
<hr>
10 14 <br>
A B 6 <br>
A F 3 <br>
B D 2 <br>
B C 3 <br>
C D 1 <br>
C E 5 <br>
D E 8 <br>
E I 5 <br>
E J 5 <br>
F G 1 <br>
G I 3 <br>
I J 3 <br>
F H 7 <br>
I H 2 <br>
A 10 <br>
B 8 <br>
C 5 <br>
D 7 <br>
E 3 <br>
F 6 <br>
G 5 <br>
H 3 <br>
I 1 <br>
J 0 <br>
<hr>
<h2>Sample Output</h2>
<hr>
Path found: ['A', 'F', 'G', 'I', 'J']


<hr>
<h2>Sample Graph II</h2>
<hr>

![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/acbb09cb-ed39-48e5-a59b-2f8d61b978a3)


<hr>
<h2>Sample Input</h2>
<hr>
Enter Heuristic Values
1. Node Heuristic: A 7
2. Node Heuristic: B 6
3. Node Heuristic: C 4
4. Node Heuristic: D 2
5. Node Heuristic: E 1
6. Node Heuristic: G 0
<hr>
<h2>Sample Output</h2>
<hr>

Heuristic Values
{'A': 7, 'B': 6, 'C': 4, 'D': 2, 'E': 1, 'G': 0}

# Output:
<img width="1259" height="436" alt="Screenshot 2026-12-09 135648" src="https://github.com/user-attachments/assets/09d22364-7dc1-441f-a0a0-4e210c9953f0" />
<img width="1034" height="613" alt="Screenshot 2026-12-09 135723" src="https://github.com/user-attachments/assets/e6ecc7c3-8539-4a5b-b504-8c97c0e6726b" />
<img width="1048" height="723" alt="Screenshot 2026-12-09 135715" src="https://github.com/user-attachments/assets/fa873987-23bf-48f1-a22a-943f8fe8042e" />

# Result:
Thus  Implemented  Search algorithm for a Graph using Python 3
