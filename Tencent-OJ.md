# 2019.08.16
## 1.拔栏杆
小Q是一个园林工，他想修缮园林的栏杆，园林中的栅栏由n根栏杆构成，第（1<=i<=n）根栏杆长度为hi。小Q的修缮工作首先需要先拔出连续k根栏杆，小Q想知道 如果连续拔k个栏杆，那拔掉的最小长度总和是多少呢？
### 输入：

### 代码：
    n, k = list(map(int, input().split()))
    arr = list(map(int, input().split()))
    _min = sum(arr[:k])
    flag = 1
    _sum = _min
    for i in range(k, n):
        _sum = _sum + arr[i] - arr[i - k]
        if _sum < _min:
            _min = _sum
            flag = i - k + 2
    print(flag)

## 2.走方块
小Q在玩一个游戏，这是一个n*m的面板上有两种符号

### 代码：
    def find(n, m, panel, begin, end, x, y):
        panel[x][y] = panel[x][y] - 1
        if x == end[0] - 1 and y == end[1] - 1 and panel[x][y] == 1:
            return True
        for i in range(4):
            a = x + dx[i]
            b = y + dy[i]
            if 0 <= a < n and 0 <= b < m and panel[a][b] == 2:
                if find(n, m, panel, begin, end, a, b):
                    return True
        panel[x][y] += 1
        return False

    maps = {".": 2, "X": 1}
    t = int(input())
    for _ in range(t):
        n, m = list(map(int, input().split()))
        panel = [list(map(lambda i: maps[i], input())) for _ in range(n)]
        begin = list(map(int, input().split()))
        end = list(map(int, input().split()))
        if find(n, m, panel, begin, end, begin[0]-1, begin[1]-1):
            print("Yes")
        else:
            print("No")

## 3.制作冰淇淋
### 代码：
    def maxGet(money, goods, prices):
        get = min(goods)  # 现在储存能成产的量
        goods = list(map(lambda x: x - get, goods))  # 更新库存
        # 将goods, prices 按照库存剩余量排序
        goods, prices = zip(*sorted(zip(goods, prices)))
        goods, prices = list(goods), list(prices)
        goods.append(float("inf"))  # 添加哨兵
        index = cost = 0
        while True:
            # 补齐index和index+1之间的差距
            gap = goods[index + 1] - goods[index]
            cost += prices[index]
            if gap * cost < money:
                money -= gap * cost
                get += gap
                index += 1
            else:
                get += money // cost
                break
        return get

    n, m = map(int, sys.stdin.readline().split(" "))
    w = list(map(int, sys.stdin.readline().split(" ")))
    v = list(map(int, sys.stdin.readline().split(" ")))
    print(maxGet(m, w, v))
## 4.航线计算

### 代码：
    def transpose(matrix):
        return [[row[col] for row in matrix] for col in range(len(a[0]))]

    def update_matrix(n, arr):
        matrix = copy.deepcopy(arr)
        arr_t = transpose(matrix)
        for i in range(n):
            for j in range(n):
                if i != j:
                    arr[i][j] = min(arr[i][j], min(arr[i]) + min(arr_t[j]))
        return arr

    N, M, Q = list(map(int, input().split()))
    airline_direct = [list(map(int, input().split())) for _ in range(M)]
    airline_special = [list(map(int, input().split())) for _ in range(Q)]
    max_val = sys.maxsize
    panel = [list(max_val for _ in range(N)) for _ in range(N)]
    for i in range(M):
        panel[airline_direct[i][0] - 1][airline_direct[i][1] - 1] = airline_direct[i][2]
    panel = update_matrix(N, panel)

    for i in range(Q):
        panel2 = copy.deepcopy(panel)
        for j in range(airline_special[i][1] - 1, airline_special[i][2]):
            if not airline_special[i][0]-1 == j:
                panel2[airline_special[i][0]-1][j] = min(panel2[airline_special[i][0]-1][j], airline_special[i][3])
        panel2 = update_matrix(N, panel2)
        print(panel2[0][N - 1])


## 5.密室探险

### 代码：
    n = int(sys.stdin.readline().strip("\n"))
    panel = [list(map(int, input().split())) for _ in range(n)]
    dp_max = [list(0 for _ in range(3)) for _ in range(n)]
    dp_max[0][:] = panel[0][:]
    dp_min = copy.deepcopy(dp_max)
    for i in range(1, n):
        # j==0
        if panel[i][0] == 0:
            dp_max[i][0] = -min(dp_min[i - 1][0], dp_min[i - 1][1])
            dp_min[i][0] = -max(dp_max[i - 1][0], dp_max[i - 1][1])
        else:
            dp_max[i][0] = max(dp_max[i - 1][0], dp_max[i - 1][1]) + panel[i][0]
            dp_min[i][0] = min(dp_min[i - 1][0], dp_min[i - 1][1]) + panel[i][0]
        # j==1
        if panel[i][1] == 0:
            dp_max[i][1] = -min(dp_min[i - 1][0], dp_min[i - 1][1], dp_min[i - 1][2])
            dp_min[i][1] = -max(dp_max[i - 1][0], dp_max[i - 1][1], dp_max[i - 1][2])
        else:
            dp_max[i][1] = max(dp_max[i - 1][0], dp_max[i - 1][1], dp_max[i - 1][2]) + panel[i][1]
            dp_min[i][1] = min(dp_min[i - 1][0], dp_min[i - 1][1], dp_min[i - 1][2]) + panel[i][1]
        # j==2
        if panel[i][2] == 0:
            dp_max[i][2] = -min(dp_min[i - 1][2], dp_min[i - 1][1])
            dp_min[i][2] = -max(dp_max[i - 1][2], dp_max[i - 1][1])
        else:
            dp_max[i][2] = max(dp_max[i - 1][2], dp_max[i - 1][1]) + panel[i][2]
            dp_min[i][2] = min(dp_min[i - 1][2], dp_min[i - 1][1]) + panel[i][2]
    print(max(dp_max[n-1][:]))

# 2019.09.01

## 1.
## 2.摆花方案

### 代码：
    def count(n, k):
        if n < k:
            return 1
        else:
            res = 0
            x = n
            y = 0
            while x >= 0:
                res += comb(x + y, x)
                x -= k
                y += 1
            return int(res)
    
    
    t, k = list(map(int, input().split()))
    for _ in range(t):
        a, b = list(map(int, input().split()))
        res = 0
        for i in range(a, b + 1):
            res += count(i, k)
        print(res)
## 3.掷硬币
### 代码：
    def ex_gcd(dividend, divisor):
        if 0 == divisor:
            # 易证明：当除数等于0时，可得 X = 1， Y = 0。假设最大公因数为被除数。
            # 注意：数学上，0和自然数没有最大公因数，此处是为了方便理解。
            return 1, 0, dividend
    
        # 得到 X2 和 Y2 的值，并且将求最大公因数的步骤混入其中了
        x2, y2, remainder = ex_gcd(divisor, dividend % divisor)
    
        # 得到 X1 和 Y1 的值
        temp = x2
        x1 = y2
        y1 = temp - int(math.floor(dividend / divisor)) * y2
    
        return x1, y1, remainder
    
    
    n, p, q = list(map(int, input().split()))
    a = 0
    b = 0
    mod = 1000000007
    for i in range(p, n - q + 1):
        a += comb(n, i) * i
        b += comb(n, i)
    inv, b, c = ex_gcd(b, mod)
    res = (a * inv) % mod
    print(res)
## 4.复读字符串
### 代码：
    n = int(input())
    T = input()
    m = int(input())
    res = 0
    for _ in range(m):
        arr = input()
        temp = arr
        for _ in range(n // len(arr)):
            temp += arr
        if temp[:n] == T:
            res += 1
    print(res)
## 5.最大的矩形 
### 代码：
    class Solution:
        def rectangleArea(self, rectangles):
            mod = 10 ** 9 + 7
    
            x_set = set()
            # 收集横坐标
            for x1, y1, x2, y2 in rectangles:
                x_set.update([x1, x2])
            # 用收集好的横坐标，切割矩形（思想1）
            x_list = sorted(list(x_set))
            index = {v: k for k, v in enumerate(x_list)}
            dp = collections.defaultdict(dict)  # 用于存储x段相同的矩形
            for x1, y1, x2, y2 in rectangles:
                i, j = index[x1], index[x2]
                for k in range(i, j):
                    dp[x_list[k], x_list[k + 1]][y1] = max(dp[x_list[k], x_list[k + 1]].get(y1, 0),
                                                           y2)  # 只需要记录同底矩形的最高长度
    
            res = 0
            # 合并y轴重合矩形（思想2）
            for x in dp:
                cur = 0
                for y in sorted(dp[x].keys()):
                    if cur < dp[x][y]:
                        if y < cur:
                            res += (dp[x][y] - cur) * (x[1] - x[0])
                        else:
                            res += (dp[x][y] - y) * (x[1] - x[0])
                        cur = dp[x][y]
                res %= mod
    
            return res
    
    
    if __name__ == "__main__":
        my_s = Solution()
        arr = [[0, 0, 2, 2], [1, 0, 2, 3], [1, 0, 3, 1]]
        res = my_s.rectangleArea(arr)
        print(res)