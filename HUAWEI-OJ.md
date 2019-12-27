## 1.零件组装
流水线上想要生产N个产品，每个产品由M个零件组成，Ai,j表示组装第i个产品的第j个零件所需要的时间。可以同时组装多个零件，但需满足：
想要组装Aij，必须先组装Ai-1,j和Ai,j-1。完成N个产品一共需要多少时间
### Input
    2 4
    10.000000 5.000000
    4.500000 3.000000
    4.499999 2.000000
    2.000000 1.000000
### Output
    21.999999
### 代码：
    M, N = list(map(int, input().split()))
    A = []
    for _ in range(N):
        A.append(list(map(float, input().split())))
    dp = [[0. for _ in range(M)] for _ in range(N)]
    dp[0][0] = A[0][0]
    for i in range(1, N):
        dp[i][0] = dp[i-1][0]+A[i][0]
    for j in range(1, M):
        dp[0][j] = dp[0][j-1]+A[0][j]
    for i in range(1, N):
        for j in range(1, M):
            dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]) + A[i][j]
    print(dp[-1][-1])
## 2.基站安装
需要在N个城市安装M个基站，允许有的城市不安装基站，计算一共有多少种安装方法
### 解题思路：
放球问题，球同，篮同，可为空
### Input
    7 3
### Output
    8
### 代码
    M, N = list(map(int, input().split()))
    dp = [[1 for _ in range(N+1)] for _ in range(M+1)]
    for i in range(2, M+1):
        for j in range(2, N+1):
            if i < j:
                dp[i][j] = dp[i][i]
            else:
                dp[i][j] = dp[i - j][j] + dp[i][j - 1]
    print(dp[-1][-1] % 1000000007)

## 3.直线交点数
在XY坐标系中，通过给定直线坐标计算直线之间的交点数量。直线坐标方程式参考：aX+bY+c=0可以假设a为1，通过两个坐标点计算b，c
### Input
    {(0,5),(5,0)}|{(0,0),(5,5)}
### Output
    1
### 代码：