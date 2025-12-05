You are given n walls arranged in a row, and each wall must be painted using one of the k available colors. The cost of painting ith wall with jth color is given by costs[i][j]. Your task is to determine the minimum total cost required to paint all the walls in such a way that no two adjacent walls share the same color. If it is impossible to paint the walls under this condition, you must return -1.

Examples:
```
Input: n = 4, k = 3,
costs[][] = [[1, 5, 7],
           [5, 8, 4],
           [3, 2, 9],
           [1, 2, 4]]

Output: 8
Explanation:
Paint wall 0 with color 0. Cost = 1
Paint wall 1 with color 2. Cost = 4
Paint wall 2 with color 1. Cost = 2
Paint wall 3 with color 0. Cost = 1
Total Cost = 1 + 4 + 2 + 1 = 8
```
```
Input: n = 5, k = 1,
costs[][] = [[5],
           [4],
           [9],
           [2],
           [1]]
Output: -1
Explanation: It is not possible to color all the walls under the given conditions.
```
Constraints:
0 ≤ n  ≤ 103
0 ≤ k  ≤ 103
1 ≤ costs[i][j]  ≤ 105

```cpp

class Solution {
  public:
 int minCost(vector<vector<int>> &costs) {
        int n = costs.size();
        int k = costs[0].size();
        
        if(k <= 1 && n > 1)
            return -1;
        else if(k == 1 && n == 1)
            return costs[0][0];
        int min1 = 1e5 + 2, min2 = 1e5 + 2;
        for(int i = 0; i < k; i++)
        {
            if(min1 == 1e5 + 2)
                min1 = costs[0][i];
            else if(costs[0][i] <= min1)
            {
                min2 = min1;
                min1 = costs[0][i];
            }
            else if(costs[0][i] < min2)
            {
                min2 = costs[0][i];
            }
        }
        
        for(int i = 1; i < n; i++)
        {
            int newMin1 = INT_MAX, newMin2 = INT_MAX;
            for(int j = 0; j < k; j++)
            {
                if(costs[i - 1][j] == min1)
                {
                    costs[i][j] += min2;
                }
                else
                {
                    costs[i][j] += min1;
                }
                
                if(newMin1 == INT_MAX)
                    newMin1 = costs[i][j];
                    
                else if(costs[i][j] <= newMin1)
                {
                    newMin2 = newMin1;
                    newMin1 = costs[i][j];
                }
                else if(costs[i][j] < newMin2)
                {
                    newMin2 = costs[i][j];
                }
                    
            }
            min1 = newMin1;
            min2 = newMin2;
        }
        return min1;
    }
};
```
