'''python
#다익스트라
import sys
import heapq
from collections import defaultdict

input = sys.stdin.readline

def dijk(g,s):
    #distance dictionary init
    dist = defaultdict(int)
    for node in g:
        dist[node] = float('inf')
    dist[s] = 0
    q = []
    heapq.heappush(q,[dist[s],s])

    while q:
        cur_cost,cur_node = heapq.heappop(q)
        print(cur_cost,cur_node,g[cur_node])
        if dist[cur_node] < cur_cost:
            continue
        for ne_node,ne_cost in g[cur_node]:
            print("cur_node :",cur_node,ne_node,ne_cost)
            cost = cur_cost+ne_cost
            if cost < dist[ne_node]:
                dist[ne_node] = cost
                heapq.heappush(q,[cost,ne_node])
    return dist
        
#input value
n,e = map(int,input().split())
graph = defaultdict(list)

for _ in range(e):
    a,b,c = map(int,input().split())
    graph[a].append([b,c])
    graph[b].append([a,c])
start,end = map(int,input().split())
distance = dijk(graph,1)

for d in distance:
    print(d,distance[d])
'''