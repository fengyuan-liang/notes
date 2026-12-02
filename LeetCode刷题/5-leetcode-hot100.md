# 日常刷题

# 回文串&子串相关&子序列

解题思路

1. 双指针
2. 定长滑动窗口
3. 不定长滑动窗口

## [5. 最长回文子串](https://leetcode.cn/problems/longest-palindromic-substring/)

中心扩散法，O(n^2)

```go
func longestPalindrome(s string) string {
	var (
		array  = []rune(s)
		maxStr = ""
	)

	for i := 0; i < len(array); i++ {
		// 寻找奇数长度的回文子串
		oddStr := expandAroundCenter(array, i, i)
		if len(oddStr) > len(maxStr) {
			maxStr = oddStr
		}

		// 寻找偶数长度的回文子串
		evenStr := expandAroundCenter(array, i, i+1)
		if len(evenStr) > len(maxStr) {
			maxStr = evenStr
		}
	}

	return maxStr
}

func expandAroundCenter(s []rune, left, right int) string {
	for left >= 0 && right < len(s) && s[left] == s[right] {
		left--
		right++
	}
	return string(s[left+1 : right])
}
```

```java
class Solution {
    public String longestPalindrome(String s) {
        String maxStr = "";
        char[] chars = s.toCharArray();
        for (int i = 0; i < chars.length; i++) {
            {
                String str = fetchLoop(s, chars, i, i);
                if (str.length() > maxStr.length()) {
                    maxStr = str;
                }
            }
            {
                String str = fetchLoop(s, chars, i, i+1);
                if (str.length() > maxStr.length()) {
                    maxStr = str;
                }
            }
        }
        return maxStr;
    }

    private String fetchLoop(String s, char[] chars, int left, int right) {
        while (left >= 0 && right < chars.length && chars[left] == chars[right]) {
            left--;
            right++;
        }
        return s.substring(left+1, right);
    }
}
```



## [3. 无重复字符的最长子串](https://leetcode.cn/problems/longest-substring-without-repeating-characters/)

```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        Map<Character, Integer> map = new HashMap<>();
        int maxLen = 0;// 用于记录最大不重复子串的长度
        int left = 0;// 滑动窗口左指针
        for (int i = 0; i < s.length(); i++) {
            if (map.containsKey(s.charAt(i))) {
                left = Math.max(left, map.get(s.charAt(i)) + 1);
            }
            // 不管是否更新left，都要更新 s.charAt(i) 的位置！
            map.put(s.charAt(i), i);
            maxLen = Math.max(maxLen, i - left + 1);
        }

        return maxLen;
    }
}
```



## [209. 长度最小的子数组](https://leetcode.cn/problems/minimum-size-subarray-sum/)

```go
// 滑动窗口
// 这里需要注意的是，当有指针固定时，左边需要持续缩小
func minSubArrayLen(target int, nums []int) (ans int) {
	ans = math.MaxInt32
	left := 0
	sum := 0

	for right, val := range nums {
		sum += val
		// 左指针需要持续缩小
		for sum >= target {
			ans = min(ans, right-left+1)
			sum -= nums[left]
			left++
		}
	}
	if ans == math.MaxInt32 {
		return 0
	}
	return ans
}

// 还有一种细节调整的写法，在循环外进行比较
func minSubArrayLen(target int, nums []int) (ans int) {
	ans = math.MaxInt32
	left := 0
	sum := 0

	for right, val := range nums {
		sum += val
		// 左指针需要持续缩小
		for sum-nums[left] >= target {
			sum -= nums[left]
			left++
		}
		if sum >= target {
			ans = min(ans, right-left+1)
		}
	}
	if ans == math.MaxInt32 {
		return 0
	}
	return ans
}

```



## [1456. 定长子串中元音的最大数目](https://leetcode.cn/problems/maximum-number-of-vowels-in-a-substring-of-given-length/)

<img src="https://cdn.fengxianhub.top/resources-master/image-20260712150343655.png" alt="image-20260712150343655" style="zoom:67%;" />

```GO
// 思路：如果枚举所有字串，会有很多重复计算，时间复杂度O(nk)
// 使用定长滑串，可以将时间复杂度优化到O(1)，思想是定长滑串左右移出一个，右边移进一个
func maxVowels(s string, k int) (ans int) {
	isVowel := func(in uint8) bool {
		if in == 'a' || in == 'e' || in == 'i' || in == 'o' || in == 'u' {
			return true
		}
		return false
	}
	cnt := 0
	for i := 0; i < len(s); i++ {
		ch := s[i]
		if isVowel(ch) {
			cnt++
		}
        // 需要先固定好k-1的长度，下面的代码直接进行滑动
		if i < k-1 {
			continue
		}
		// 更新子串最大值
		ans = max(ans, cnt)
		// 移除左边的子串
		if isVowel(s[i-k+1]) {
			cnt--
		}
	}
	return
}

```

```java
public int maxVowels(String s, int k) {
    int max = 0;
    int cnt = 0;
    char[] chars = s.toCharArray();
    Set<Character> set = Set.of('a', 'e', 'i', 'o', 'u');
    for (int i = 0; i < k; i++) {
        if (set.contains(chars[i])) {
            cnt++;
            max++;
        }
    }
    for (int i = 0; i < chars.length - k ; i++) {
        // 将index = i 移除
        if (set.contains(chars[i])) {
            cnt--;
        }
        // 将 i + k加入
        if (set.contains(chars[i + k])) {
            cnt++;
        }
        if (cnt > max) {
            max = cnt;
        }
    }
    return max;
}
```



## [76. 最小覆盖子串](https://leetcode.cn/problems/minimum-window-substring/)

```go
func minWindow(s string, t string) string {
    
}
```

## [128. 最长连续序列](https://leetcode.cn/problems/longest-consecutive-sequence/)

```java
public int longestConsecutive(int[] nums) {
    Set<Integer> set = new HashSet<>();
    for (int num : nums) {
        set.add(num);
    }
    int ans = 0;
    for (Integer num : set) {
        // 如果num-1在集合里，说明不是最小值
        if (set.contains(num - 1)) {
            continue;
        }
        int cnt = 0;
        // 找到最小值了
        while (set.contains(num)) {
            cnt++;
            num++;
        }
        ans = Math.max(ans, cnt);
    }
    return ans;
}
```

# 链表相关

```go
type ListNode struct {
	Val  int
	Next *ListNode
}
```

## [LCR 024. 反转链表](https://leetcode.cn/problems/UHnkqh/)

```go
func reverseList(head *ListNode) *ListNode {
    if head == nil || head.Next == nil {
        return head
    }
    prev := reverseList(head.Next)
    head.Next.Next = head
    head.Next = nil
    return prev
}

// 非递归
func reverseList(head *ListNode) *ListNode {
	var (
		pre *ListNode
		post *ListNode
	)
	
	for head != nil {
		post = head.Next
		head.Next = pre
		pre = head
		head = post
	}
	
	return pre
}
```

```java
class Solution {
    public ListNode reverseList(ListNode head) {
        if (head == null || head.next == null) {
            return head;
        }
        var post = reverseList(head.next);
        head.next.next = head;
        head.next = null;
        return post;
    }
}
```





## [92. 反转链表 II](https://leetcode.cn/problems/reverse-linked-list-ii/)

> 翻转指定区间链表

思路

<img src="https://cdn.fengxianhub.top/resources-master/image-20260907023259814.png" alt="image-20260907023259814" style="zoom:50%;" />



```go
func reverseBetween(head *ListNode, left int, right int) *ListNode {
	dummy := &ListNode{Next: head}
	p0 := dummy
	for range left - 1 {
		p0 = p0.Next
	}
	p0Next := p0.Next
	p1 := dummy.Next
	for range right - 1 {
		p1 = p1.Next
	}
	var dfs func(node *ListNode) *ListNode
	dfs = func(node *ListNode) *ListNode {
		if node == nil || node.Next == nil {
			return node
		}
		post := dfs(node.Next)
		node.Next.Next = node
		node.Next = nil
		return post
	}
	p1Next := p1.Next
	// 切断尾部节点
	p1.Next = nil
	reversedList := dfs(p0.Next)
	p0.Next = reversedList
	p0Next.Next = p1Next
	return dummy.Next
}
```



```java
public ListNode reverseBetween(ListNode head, int left, int right) {
    ListNode dummyNode = new ListNode(-1, head);
    ListNode leftNode = dummyNode, rightNode = head;
    for (int i = 0; i < left - 1; i++) {
        leftNode = leftNode.next;
    }
    for (int i = 0; i < right - 1; i++) {
        rightNode = rightNode.next;
    }
    ListNode rightNodeNext = rightNode.next;
    rightNode.next = null;
    ListNode leftNodeNext = leftNode.next;
    leftNode.next = reverseList(leftNode.next);
    leftNodeNext.next = rightNodeNext;
    return dummyNode.next;
}

private ListNode reverseList(ListNode head) {
    if (head == null || head.next == null) {
        return head;
    }
    ListNode post = reverseList(head.next);
    head.next.next = head;
    head.next = null;
    return post;
}
```





## [25. K 个一组翻转链表](https://leetcode.cn/problems/reverse-nodes-in-k-group/)

思路

![image-20260907025957934](https://cdn.fengxianhub.top/resources-master/image-20260907025957934.png)

![image-20260907030010788](https://cdn.fengxianhub.top/resources-master/image-20260907030010788.png)

```go
func reverseKGroup(head *ListNode, k int) *ListNode {
	if head == nil || k <= 1 {
		return head
	}

	// 计算链表长度
	cnt := 0
	for node := head; node != nil; node = node.Next {
		cnt++
	}

	// 递归翻转函数
	var dfs func(node *ListNode) *ListNode
	dfs = func(node *ListNode) *ListNode {
		if node == nil || node.Next == nil {
			return node
		}
		newHead := dfs(node.Next)
		node.Next.Next = node
		node.Next = nil
		return newHead
	}

	dummy := &ListNode{Next: head}
	p0 := dummy

	// 处理每一组
	for ; cnt >= k; cnt -= k {
		// 1. 找到当前组的尾节点 p1
		p1 := p0
		for range k {
			p1 = p1.Next
		}

		// 2. 保存下一组的起始节点
		nextGroup := p1.Next

		// 3. 断开当前组
		p1.Next = nil

		// 4. 保存当前组的起始节点（翻转后会变成尾节点）
		groupStart := p0.Next

		// 5. 翻转当前组
		reversedHead := dfs(p0.Next)

		// 6. 连接回链表
		p0.Next = reversedHead
		groupStart.Next = nextGroup

		// 7. 移动 p0 到当前组的尾节点
		p0 = groupStart
	}

	return dummy.Next
}
```

可以把反转链表，反转指定区间链表拼起来一起用

```java
class Solution {
    public ListNode reverseKGroup(ListNode head, int k) {
        int listLength = 0;
        ListNode cur = head;
        while (cur != null) {
            listLength++;
            cur = cur.next;
        }
        for (int i = 0; listLength >= k; listLength -= k, i += k) {
            head = reverseBetween(head, i + 1, i + k);
        }
        return head;
    }

    public ListNode reverseBetween(ListNode head, int left, int right) {
        ListNode dummyNode = new ListNode(-1, head);
        ListNode leftNode = dummyNode, rightNode = head;
        for (int i = 0; i < left - 1; i++) {
            leftNode = leftNode.next;
        }
        for (int i = 0; i < right - 1; i++) {
            rightNode = rightNode.next;
        }
        ListNode rightNodeNext = rightNode.next;
        rightNode.next = null;
        ListNode leftNodeNext = leftNode.next;
        leftNode.next = reverseList(leftNode.next);
        leftNodeNext.next = rightNodeNext;
        return dummyNode.next;
    }

    private ListNode reverseList(ListNode head) {
        if (head == null || head.next == null) {
            return head;
        }
        ListNode post = reverseList(head.next);
        head.next.next = head;
        head.next = null;
        return post;
    }

}
```



```java
public ListNode reverseKGroup(ListNode head, int k) {
    int listLength = 0;
    ListNode cur = head;
    while (cur != null) {
        listLength++;
        cur = cur.next;
    }
    ListNode dummyNode = new ListNode(-1, head);
    for (int i = 0; i < listLength && listLength - i >= k; i += k) {
        var p0 = dummyNode;
        var p1 = dummyNode.next;
        for (int j = 0; j < i; j++) {
            p0 = p0.next;
        }
        for (int j = 0; j < i + k - 1; j++) {
            p1 = p1.next;
        }
        var p1Next = p1.next;
        var p0Next = p0.next;
        p1.next = null;
        p0.next = reverseList(p0.next);
        p0Next.next = p1Next;
    }
    return dummyNode.next;
}

private ListNode reverseList(ListNode head) {
    if (head == null || head.next == null) {
        return head;
    }
    ListNode post = reverseList(head.next);
    head.next.next = head;
    head.next = null;
    return post;
}
```



## [21. 合并两个有序链表](https://leetcode.cn/problems/merge-two-sorted-lists/)

```go
func mergeTwoLists(list1 *ListNode, list2 *ListNode) *ListNode {
	prev := new(ListNode)
	currentNode := prev
	for list1 != nil && list2 != nil {
		if list1.Val < list2.Val {
			currentNode.Next = list1
			list1 = list1.Next
		} else {
			currentNode.Next = list2
			list2 = list2.Next
		}
		currentNode = currentNode.Next
	}
	// 将剩余的接上
	if list1 != nil {
		currentNode.Next = list1
	}
	if list2 != nil {
		currentNode.Next = list2
	}
	return prev.Next
}
```

```java
public ListNode mergeTwoLists(ListNode list1, ListNode list2) {
    var dummyNode = new ListNode();
    var result = dummyNode;
    while (!(list1 == null || list2 == null)) {
        if (list1.val < list2.val) {
            dummyNode.next = list1;
            list1 = list1.next;
        } else {
            dummyNode.next = list2;
            list2 = list2.next;
        }
        dummyNode = dummyNode.next;
    }
    if (list1 != null) {
        dummyNode.next = list1;
    }
    if (list2 != null) {
        dummyNode.next = list2;
    }
    return result.next;
}
```





## [23. 合并 K 个升序链表](https://leetcode.cn/problems/merge-k-sorted-lists/)

```go
func mergeKLists(lists []*ListNode) *ListNode {
    if len(lists) == 0 {
		return nil
	}
    if len(lists) == 1 {
		return lists[0]
	}
	for i := 0; i + 1 < len(lists); i++ {
		lists[i+1] = mergeTwoLists(lists[i], lists[i+1])
	}
	return lists[len(lists) - 1]
}

func mergeTwoLists(list1 *ListNode, list2 *ListNode) *ListNode {
	prev := new(ListNode)
	currentNode := prev
	for list1 != nil && list2 != nil {
		if list1.Val < list2.Val {
			currentNode.Next = list1
			list1 = list1.Next
		} else {
			currentNode.Next = list2
			list2 = list2.Next
		}
		currentNode = currentNode.Next
	}
	// 将剩余的接上
	if list1 != nil {
		currentNode.Next = list1
	}
	if list2 != nil {
		currentNode.Next = list2
	}
	return prev.Next
}
```

**二分法优化**

```go
func mergeKLists(lists []*ListNode) *ListNode {
    if len(lists) == 0 {
        return nil
    }
    return mergeHelper(lists, 0, len(lists)-1)
}

func mergeHelper(lists []*ListNode, start, end int) *ListNode {
    if start == end {
        return lists[start]
    }
    if start < end {
        mid := (start + end) / 2
        left := mergeHelper(lists, start, mid)
        right := mergeHelper(lists, mid+1, end)
        return mergeTwoLists(left, right)
    }
    return nil
}
```

## [19. 删除链表的倒数第 N 个结点](https://leetcode.cn/problems/remove-nth-node-from-end-of-list/)

快慢指针，快指针先领先 n 个位置，然后一起往后，当快指针为 nil 时，慢指针指向的位置就是需要删除的节点

```go
func removeNthFromEnd(head *ListNode, n int) *ListNode {
        dummy := &ListNode{0, head}
        slow, fast := dummy, dummy

        // 移动 fast 指针 N 步
        for i := 0; i <= n; i++ {
            fast = fast.Next
        }

        // 同时移动 slow 和 fast 指针
        for fast != nil {
            slow = slow.Next
            fast = fast.Next
        }

        // 删除倒数第 N 个节点
        slow.Next = slow.Next.Next

        return dummy.Next
}
```

使用哨兵节点进行辅助。什么时候需要使用哨兵节点呢？当需要移除头节点的时候

```go
func removeNthFromEnd(head *ListNode, n int) *ListNode {
	dummy := &ListNode{Next: head}
	length := findListNodeLength(head)
	index := length - n
	temp := dummy

	if index < 0 || head == nil {
		return nil
	}

	for i := 0; i < index; i++ {
		temp = temp.Next
	}

	// 删除节点
	if temp.Next != nil {
		temp.Next = temp.Next.Next
	}

	return dummy.Next
}

func findListNodeLength(head *ListNode) int {
	cnt := 0
	temp := head
	for temp != nil {
		cnt++
		temp = temp.Next
	}
	return cnt
}
```



```java
// 缺点，先遍历了一遍链表，有什么办法只需要遍历一遍链表嘛，
public ListNode removeNthFromEnd(ListNode head, int n) {
    var cur = head;
    int cnt = 0;
    var dummyNode = new ListNode(-1, head);
    while (cur != null) {
        cnt++;
        cur = cur.next;
    }
    cur = dummyNode;
    for (int i = 0; i < cnt - n; i++) {
        cur = cur.next;
    }
    cur.next = cur.next.next;
    return dummyNode.next;
}

// 快慢指针优化
public ListNode removeNthFromEnd(ListNode head, int n) {
    var dummyNode = new ListNode(-1, head);
    ListNode slow = dummyNode, fast = dummyNode;
    for (int i = 0; i <= n; i++) {
        fast = fast.next;
    }
    while (fast != null) {
        slow = slow.next;
        fast = fast.next;
    }
    slow.next = slow.next.next;
    return dummyNode.next;
}
```





# 动态规划

动态规划的核心是：`状态定义`和`状态转移方程`

![image-20240114231958730](https://cdn.fengxianhub.top/resources-master/image-20240114231958730.png)

## [198. 打家劫舍](https://leetcode.cn/problems/house-robber/)

思路：从最后一个元素进行枚举，如果最后一个元素选，则问题变成【n-2】的子问题，如果选，则变成【n-1】的子问题，所以很容易得到递归方程

```go
dfs(i) = max(dfs(i - 1), dfs(i - 2) + nums[i])
```

递归的时间复杂度是指数级别的，下面的代码会超时

```python
public int rob(int[] nums) {
    return dfs(nums, nums.length - 1);
}

private int dfs(int[] nums, int n) {
    if (n < 0) {
        return 0;
    }
    return Math.max(dfs(nums, n - 2) + nums[n], dfs(nums, n - 1));
}
```

这题我们可以先看成简单的回溯题，但是回溯时间复杂度是指数级别，比较高，我们可以缓存一下搜索到的结果

可以看到下面的两棵搜索树里，有重复的`dfs(2)`的计算

![image-20231225225705498](https://cdn.fengxianhub.top/resources-master/image-20231225225705498.png)

优化后我们可以看到现在这颗 BST 只有 n 个节点了，所以时间复杂度是`O(n)`

![image-20231225225825869](https://cdn.fengxianhub.top/resources-master/image-20231225225825869.png)



```python
public int rob(int[] nums) {
    return dfs(nums, nums.length - 1);
}

private final Map<Integer, Integer> memo = new HashMap<>();

private int dfs(int[] nums, int n) {
    if (n < 0) {
        return 0;
    }
    Integer result = memo.get(n);
    if (Objects.nonNull(result)) {
        return result;
    }

    result = Math.max(dfs(nums, n - 2) + nums[n], dfs(nums, n - 1));

    memo.put(n, result);

    return result;
}
```

当然我们可以不用 cache 的装饰器，我们可以自己记录之前搜索过的值

```go
func rob(nums []int) int {
    // 缓存子问题的值
    var (
        n = len(nums)
        cache = func() []int {
            memo := make([]int, n)
            for i := range memo {
                memo[i] = -1 // -1 表示没有计算过
            }
            return memo
        }()
    )
	var dfs func(int) int
	dfs = func(index int) (res int) {
		if index < 0 {
			return
		}
        // 如果已经有子问题的解了 就不往下找了
        if cache[index] != -1 {
            return cache[index]
        }
		// 把问题拆分为最后一个元素 选与不选两种清空
		res = max(dfs(index-1), dfs(index-2)+nums[index])
        // 缓存结果
        cache[index] = res
        return res
	}
	return dfs(len(nums) - 1)
}

func max(i, j int) int {
	if i > j {
		return i
	}
	return j
}
```

还能不能再优化下呢，我们仔细观察就能发现

我们能知道`dfs(1)` 和 `dfs(0)`  归到了 `dfs(2)`，`dfs(2)`  和`dfs(1)` 归到了`dfs(3)` 

所以我们可以直接去掉递归中递的部分，直接从底部往上归

![image-20261108165815743](https://cdn.fengxianhub.top/resources-master/image-20261108165815743.png)

![image-20261108170017342](https://cdn.fengxianhub.top/resources-master/image-20261108170017342.png)

我们可以将 dfs 改为数组，然后将递归改为循环，注意上面可能产生负数下标，所以进行`+2`

可以看到，其实`f[i + 2] = Math.max(f[i] + nums[i], f[i + 1])`跟递归时的`dfs(i) = max(dfs(i - 1), dfs(i - 2) + nums[i])` 是一样的

```python
public int rob(int[] nums) {
    int[] f = new int[nums.length + 2];
    for (int i = 0; i < nums.length; i++) {
        f[i + 2] = Math.max(f[i] + nums[i], f[i + 1]);
    }
    return f[nums.length + 1];
}
```

此时空间复杂度为`O(n)`，那么如何降到`O(1)`呢

![image-20231225234930423](https://cdn.fengxianhub.top/resources-master/image-20231225234930423.png)

```python
class Solution:
    def rob(self, nums: List[int]) -> int:
        f0 = f1 = 0
        for i, x in enumerate(nums):
            new_f = max(f1, f0 + x)
            f0 = f1
            f1 = new_f
            # f0, f1 = f1, max(f1, f0 + x)
        return f1
```

```go
func rob(nums []int) int {
    var f0, f1 int
    for _, value := range nums {
        f0, f1 = f1, max(f1, f0 + value)
    }
    println(f0)
    return f1
}

func max(i, j int) int {
	if i > j {
		return i
	}
	return j
}
```

## [70. 爬楼梯](https://leetcode.cn/problems/climbing-stairs/)

```java
private Map<Integer, Integer> memo = new HashMap<>();
public int climbStairs(int n) {
    if (n <= 1) {
        return 1;
    }
    Integer count = memo.get(n);
    if (Objects.nonNull(count)) {
        return count;
    }
    int result = climbStairs(n - 1) + climbStairs(n - 2);
    memo.put(n, result);
    return result;
}
```



## 背包问题

背包问题是选或不选思想的体现

![image-20240114233057463](https://cdn.fengxianhub.top/resources-master/image-20240114233057463.png)

![image-20231226001226570](https://cdn.fengxianhub.top/resources-master/image-20231226001226570.png)

## 背包问题template

常见的`0-1背包`标准代码如下

```python
# capacity 背包的容量
# w[i]:第 i 个物品的体积
# v[i]: 第 i 个物品的价值
# 返回所选物品体积和不超过capacity的前提下所能得到的最大价值和
def zero_one_knapsack(capacity: int, w: List[int], v: List[int]) -> int:
    n = len(w)
	@cache
    def dfs(i, c):
        if i < 0:
            return 0
        if c < w[i]:
            return dfs(i - 1, c)
        return max(dfs(i - 1, c), dfs(i - 1, c - w[i]) + v[i])

    return dfs(n - 1, capacity)
```

来份golang的

```go
// capacity 背包容量 w[i] 第i个物品的体积 v[i] 第i个物品的价值
func zero_one_knapsack(capacity int, w []int, v []int) (ans int) {
    var (
        n = len(w)
        memo = make([][]int, n)
        dfs func(i, c int) int
    )
    // memo全部初始化为-1表示没有访问过当前index
    for i := range memo {
        for j := range memo[i] {
            memo[i][j] = -1
        }
    }
    dfs = func(i, c int) int {
        if i < 0 {
            return 0
        }
        // 如果i访问过了 直接返回
        if memo[i][c] != -1 {
            return memo[i][c]
        }
        // 如果当前物品容量大于背包现有容量 放弃
        if w[i] > c {
            return dfs(i-1, c)
        }
        res := max(dfs(i-1, c), dfs(i-1, c-w[i]) + v[i])
        memo[i][c] = res
        return res
    }
    return dfs(n-1, capacity)
}
```



## 01 背包

>01背包：选和不选

### [494. 目标和](https://leetcode.cn/problems/target-sum/)

<img src="https://cdn.fengxianhub.top/resources-master/image-20250412133710631.png" alt="image-20250412133710631" style="zoom:67%;" />

这题是 01 背包的变形

![image-20231226003340409](https://cdn.fengxianhub.top/resources-master/image-20231226003340409.png)

```python
class Solution:
    def findTargetSumWays(self, nums: List[int], target: int) -> int:
        # p = 添加正数的数的和
        # s - p = 添加负数的数（s为总数）
        # p - (s - p) =  t (target 结果) => 2p - s = t
        # p = (t + s) / 2
        target += sum(nums)
        if target < 0 or target % 2:
            return 0
        target //= 2
        n = len(nums)
        @cache
        def dfs(i, c):
            if i < 0:
                return 1 if c == 0 else 0
            if c < nums[i]:
                return dfs(i - 1, c)
            return dfs(i - 1, c) + dfs(i - 1, c - nums[i])

        return dfs(n - 1, target)


# capacity 背包的容量
# w[i]:第 i 个物品的体积
# v[i]: 第 i 个物品的价值
# 返回所选物品体积和不超过capacity的前提下所能得到的最大价值和
def zero_one_knapsack(capacity: int, w: List[int], v: List[int]) -> int:
    n = len(w)
    @cache
    def dfs(i, c):
        if i < 0:
            return 0
        if c < w[i]:
            return dfs(i - 1, c)
        return max(dfs(i - 1, c), dfs(i - 1, c - w[i]) + v[i])

    return dfs(n - 1, capacity)
```

```java
Map<String, Integer> memo = new HashMap<>();

private int[] nums;
private int target;

public int findTargetSumWays(int[] nums, int target) {
    this.nums = nums;
    this.target = target;
    return dfs(0, 0);
}

private int dfs(int n, int sum) {
    if (n == nums.length) {
        return sum == target ? 1 : 0;
    }
    String key = n + "," + sum;          // 状态 = (下标, 当前和)
    Integer cached = memo.get(key);
    if (cached != null) return cached;

    int res = dfs(n + 1, sum + nums[n])   // 选正
        + dfs(n + 1, sum - nums[n]);  // 选负
    memo.put(key, res);
    return res;
}
```



> 上面的代码时间复杂度为`o(n * target)`，空间复杂度也一样
>
> 这里空间复杂度还可以再优化一下

改成递推式

![image-20240114235816155](https://cdn.fengxianhub.top/resources-master/image-20240114235816155.png)

按照一比一的翻译

```python
class Solution:
    def findTargetSumWays(self, nums: List[int], target: int) -> int:
        # p = 添加正数的数的和
        # s - p = 添加负数的数（s为总数）
        # p - (s - p) = t (target 结果) => 2p - s = t
        # p = (t + s) / 2
        target += sum(nums)
        if target < 0 or target % 2:
            return 0
        target //= 2
        n = len(nums)
        f = [[0] * (target + 1) for _ in range(n + 1)]
        f[0][0] = 1

        for i, x in enumerate(nums):
            for c in range(target + 1):
                if c < x:
                    f[i + 1][c] = f[i][c]
                else:
                    f[i + 1][c] = f[i][c] + f[i][c - x]
        return f[n][target]
```

是不是可以再优化一下呢 当然是可以的 我们可以用一个数组并且倒着算来得到正确的结果

```python
class Solution:
    def findTargetSumWays(self, nums: List[int], target: int) -> int:
        target += sum(nums)
        if target < 0 or target % 2:
            return 0
        target //= 2

        n = len(nums)
        f = [[0] * (target + 1) for _ in range(2)]
        f[0][0] = 1
        for i, x in enumerate(nums):
            for c in range(target + 1):
                if c < x:
                    f[(i + 1) % 2][c] = f[i % 2][c]
                else:
                    f[(i + 1) % 2][c] = f[i % 2][c] + f[i % 2][c - x]
        return f[n % 2][target]
```



```java
public int findTargetSumWays(int[] nums, int target) {
    int sum = 0;
    for (int x : nums) sum += x;
    if (Math.abs(target) > sum) return 0;

    int offset = sum;                 // 和的范围 [-sum, sum] 平移到 [0, 2sum]
    int width = 2 * sum + 1;
    int[] dp = new int[width];
    dp[offset] = 1;                   // 初始和 0 有 1 种方案

    for (int x : nums) {
        int[] next = new int[width];
        for (int s = 0; s < width; s++) {
            if (dp[s] == 0) continue;
            next[s + x] += dp[s];              // 加正
            next[s - x] += dp[s];              // 加负
        }
        dp = next;
    }
    return dp[offset + target];
}
```





当然也可以用回溯来做，但是回溯的时间复杂度是`O(n^2)`

```go
func findTargetSumWays(nums []int, target int) (result int) {
    var (
        n = len(nums)
        dfs func(i int, currentSum int)
    )

    dfs = func(i int, currentSum int) {
        if i == n {
            if currentSum == target {
                result++
            }
            return
        }
		dfs(i + 1, currentSum + nums[i])
		dfs(i + 1, currentSum - nums[i])
    }


    dfs(0, 0)

    return
}
```

### [2915. 和为目标值的最长子序列的长度](https://leetcode.cn/problems/length-of-the-longest-subsequence-that-sums-to-target/)

记忆化搜索

```go
func lengthOfLongestSubsequence(nums []int, target int) (result int) {
    var (
        n = len(nums)
        dfs func(i, c int) int
        memo = make([][]int, n)
    )
    for index := range memo {
        memo[index] = make([]int, target+1)
    }
    dfs = func(i, c int) int {
        if i < 0 {
            if c == 0 {
                return 0
            }
            return -10000
        }
        if memo[i][c] != 0 {
            return memo[i][c]
        }
        if nums[i] > c {
            return dfs(i - 1, c)
        }
        memo[i][c] = max(dfs(i - 1, c), dfs(i - 1, c - nums[i]) + 1)
        return memo[i][c]
    }
    r := dfs(n - 1, target)
    if r < 0 {
        return -1
    }
    return  r
}
```

递推

```go
func lengthOfLongestSubsequence(nums []int, target int) (result int) {
    var (
        n = len(nums)
        dp = make([][]int, n + 1)
    )
    for i := range dp {
        dp[i] = make([]int, target+1)
        for j := range dp[i] {
            dp[i][j] = -1 << 31 // 设置为最小值
        }
    }

    dp[0][0] = 0

    for i, x := range nums {
        for c := 0; c <=  target; c++ {
            dp[i + 1][c] = max(dp[i][c], dp[i + 1][c])
            if c >= x {
                 dp[i + 1][c] = max(dp[i][c - x] + 1, dp[i + 1][c])
            }
        }
    }
    result = dp[n][target]
    if result <= 0 {
        return - 1
    }
    return result
}
```

优化空间

```go

```

## 完全背包

完全背包和 01 背包主要区别就是可以重复选择某个元素，所以递归的`i`并不需要减少

![image-20240120233121363](https://cdn.fengxianhub.top/resources-master/image-20240120233121363.png)

### [322. 零钱兑换](https://leetcode.cn/problems/coin-change/)

```python
class Solution:
    def coinChange(self, coins: List[int], amount: int) -> int:
        n = len(coins)
        @cache
        def dfs(i, c):
            if i < 0:
                return 0 if c == 0 else inf
            if c < coins[i]:
                return dfs(i - 1, c)
            return min(dfs(i - 1, c), dfs(i, c - coins[i]) + 1)
        ans = dfs(n - 1, amount)
        return ans if ans < inf else -1
```

```go
func coinChange(coins []int, amount int) int {
	var (
		n    = len(coins)
		dfs  func(i, c int) int
		memo = make([][]int, n)
	)
	for i := range memo {
		memo[i] = make([]int, amount+1)
		for j := range memo[i] {
			memo[i][j] = -1 // 初始化为-1
		}
	}
	dfs = func(i, c int) int {
		if i < 0 {
			if c == 0 {
				return 0
			} else {
				return 100000 // 这里如果用math.MaxInt 会溢出变成负数
			}
		}
        if memo[i][c] != -1 {
            return memo[i][c]
        }
		if c < coins[i] {
			return dfs(i-1, c)
		}
		cnt := min(dfs(i-1, c), dfs(i, c-coins[i])+1)
		memo[i][c] = cnt
		return cnt
	}
	result := dfs(n-1, amount)
	if result == 100000 {
		return -1
	}
	return result
}
```

改成递推

```python
func coinChange(coins []int, amount int) int {
    max := amount + 1
    dp := make([]int, amount+1)
    for i := range dp {
        dp[i] = max
    }
    dp[0] = 0

    for i := 1; i <= amount; i++ {
        for j := 0; j < len(coins); j++ {
            if coins[j] <= i {
                dp[i] = min(dp[i], dp[i-coins[j]]+1)
            }
        }
    }

    if dp[amount] == max {
        return -1
    }
    return dp[amount]
}
```

那啥时候是正序，啥时候是倒序呢

![image-20240121162138766](https://cdn.fengxianhub.top/resources-master/image-20240121162138766.png)

>动态规划解法

```go
func change(amount int, coins []int) int {
    dp := make([]int, amount+1)
    dp[0] = 1
    for _, coin := range coins {
        for i := coin; i <= amount; i++ {
            dp[i] += dp[i-coin]
        }
    }
    return dp[amount]
}
```

java版本

```java
public int coinChange(int[] coins, int amount) {
    int[][] memo = new int[coins.length][amount + 1];
    for (int[] ints : memo) {
        Arrays.fill(ints, -1);
    }
    int res = dfs(coins.length - 1, amount, coins, memo);
    return res == Integer.MAX_VALUE ? -1 : res;
}

private int dfs(int index, int amount, int[] coins, int[][] memo) {
    if (amount == 0) {
        return 0;
    }
    if (index < 0) {
        return Integer.MAX_VALUE;
    }
    if (memo[index][amount] != -1) {
        return memo[index][amount];
    }
    // 当前金币比背包里的还多，放弃
    if (coins[index] > amount) {
        return dfs(index - 1, amount, coins, memo);
    }
    // 不选
    int notUseCnt = dfs(index - 1, amount, coins, memo);
    // 选
    int useCnt = dfs(index, amount - coins[index], coins, memo);
    if (useCnt != Integer.MAX_VALUE) {
        useCnt++;
    }
    int cnt = Math.min(notUseCnt, useCnt);
    memo[index][amount] = cnt;
    return cnt;
}
```

我们看上面dfs的签名

```java
dfs(index, amount) // 含义：用 coins[0..index] 凑出 amount 的最少硬币数
```

翻译成状态转移方程为

>`dp[i][c]` = 用前 `i+1` 种硬币（即 `coins[0..i]`）凑出金额 `c` 的最少硬币数
>
>`dp[i][c]`  = min(`dp[i][c - coins[i]]  + 1`, `dp[i-1][c] `)

```java
// `dp[i][c]`  = min(`dp[i][c - coins[i]]  + 1`, `dp[i-1][c] `)
public int coinChange(int[] coins, int amount) {
    int[][] dp = new int[coins.length][amount + 1];
    int INF = Integer.MAX_VALUE;
    for (int[] arr : dp) {
        Arrays.fill(arr, INF);
    }
    // 金额为0
    for (int i = 0; i < coins.length; i++) {
        dp[i][0] = 0;
    }
    // 方程初始项 dp[0][c]
    for (int c = 1; c <= amount; c++) {
        if (c % coins[0] == 0) {
            dp[0][c] = c / coins[0];
        }
    }
    // 状态转移
    for (int i = 1; i < coins.length; i++) {
        for (int c = 1; c <= amount; c++) {
            // 不选
            dp[i][c] = dp[i - 1][c];
            // 选 要看是否能选
            if (coins[i] <= c && dp[i][c - coins[i]] != INF) {
                dp[i][c] = Math.min(dp[i][c - coins[i]] + 1, dp[i - 1][c]);
            }
        }
    }
    return dp[coins.length - 1][amount] == INF ? -1 : dp[coins.length - 1][amount];
}
```

>上一版的状态转移方程为 `dp[i][c]`  = min(`dp[i][c - coins[i]]  + 1`, `dp[i-1][c] `)
>
>g
>
>改成一维为 `dp[c] = min(dp[c], dp[c - coins[i] + 1])`

```java
public int coinChange(int[] coins, int amount) {
    int INF = Integer.MAX_VALUE;
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, INF);
    dp[0] = 0;

    for (int coin : coins) {                    // 外层：每种硬币
        for (int c = coin; c <= amount; c++) {  // 内层：正序，从 coin 开始
            if (dp[c - coin] != INF) {          // 防 INF + 1 溢出
                dp[c] = Math.min(dp[c], dp[c - coin] + 1);
            }
        }
    }

    return dp[amount] == INF ? -1 : dp[amount];
}
```

### [518. 零钱兑换 II](https://leetcode.cn/problems/coin-change-ii/)

dfs + 记忆化搜索

时间复杂度 `O(n × amount)`，空间 `O(n × amount)`（memo）+ `O(amount)`

```java
public int change(int amount, int[] coins) {
    int[][] memo = new int[coins.length][amount + 1];
    for (int[] row : memo) Arrays.fill(row, -1);   // -1 表示未计算
    return dfs(amount, coins.length - 1, coins, memo);
}

// 返回：用 coins[0..index] 凑出 amount 的方案数
private int dfs(int amount, int index, int[] coins, int[][] memo) {
    if (amount == 0) {
        return 1;                       // 凑好了，算一种方案
    }
    if (index < 0) {
        return 0;                       // 没硬币了还没凑出，0 种
    }
    if (memo[index][amount] != -1) {
        return memo[index][amount];     // 缓存命中
    }

    int res = 0;
    // 不选 coins[index]
    res += dfs(amount, index - 1, coins, memo);
    // 选一枚 coins[index]，之后还能继续选 coins[index]（完全背包）
    if (coins[index] <= amount) {
        res += dfs(amount - coins[index], index, coins, memo);
    }

    memo[index][amount] = res;
    return res;
}
```

动态规划

```java
public int change(int amount, int[] coins) {
    int[] dp = new int[amount + 1];
    dp[0] = 1;                          // 凑 0 元：1 种方案（什么都不选）
    for (int coin : coins) {
        for (int c = coin; c <= amount; c++) {   // 正序！完全背包
            dp[c] += dp[c - coin];
        }
    }
    return dp[amount];
}
```

## [4123. 删除数组的最小代价](https://leetcode.cn/problems/minimum-cost-to-delete-array/)

状态机dp思路

我们要在`[1, n-2]`中选偶数个数

`[1, i]`中选偶数个数

`nums[i]`不选 => `[1, i-1]`选偶数个数 `f[i-1][0]`

`nums[i]`选 => `[1, i-1]`选奇数个数 `f[i-1][1] + nums[i]`

都能转换为规模更小的子问题

定义`f[i][0]`表示从`[1, i]`选偶数个数的最小元素和

定义`f[i][1]`表示从`[1, i]`选奇数个数的最小元素和

由此可以得出状态转移方程

`f[i][0] = min(f[i-1][0], f[i-1][1] + nums[i])`

`f[i][1] = min(f[i-1][1], f[i-1][0] + nums[i])`

```java
public long minCost(int[] nums) {
    int n = nums.length;
    long[][] dp = new long[n][2];
    // dp[i][0]: 考虑前 i 个内部节点，第 i 个不选
    // dp[i][1]: 考虑前 i 个内部节点，第 i 个选
    dp[0][0] = 0;
    dp[0][1] = Long.MAX_VALUE / 2;  // 首元素已选，dp[0] 不能选

    for (int i = 1; i < n - 1; i++) {   // 只到 n-2
        dp[i][0] = Math.min(dp[i-1][0], dp[i-1][1] + nums[i]);
        dp[i][1] = Math.min(dp[i-1][1], dp[i-1][0] + nums[i]);
    }

    return nums[0] + nums[n-1] + dp[n-2][0];
}
```

简化写法后

```java
public long minCost(int[] nums) {
    long f0 = 0;
    long f1 = Long.MAX_VALUE / 2;  // 首元素已选，dp[0] 不能选
    for (int i = 1; i < nums.length - 1; i++) {
        long nf0 = Math.min(f0, f1 + nums[i]);
        long nf1 = Math.min(f1, f0 + nums[i]);
        f0 = nf0;
        f1 = nf1;
    }
    return f0 + nums[0] +  nums[nums.length - 1];
}
```

## [343. 整数拆分](https://leetcode.cn/problems/integer-break/)

主要看如何拆解子问题，对于`f(n) = 1 * f(n-1) or = 2 * f(n-2)  `

很容易看到递推公式`f(n) = max(1 * f(n-1), 2 * f(n-2)) ... i * f(n - i)  `

所以暴力解法 + 记忆化搜索如下

```java
// f(n) = max(f(n - 1) * 1, ... f(n - i) * i)
public int integerBreak(int n) {
    int[] memo = new int[n + 1];
    Arrays.fill(memo, -1);
    return dfs(n, memo);
}

private int dfs(int n, int[] memo) {
    if (n == 2) {
        return 1;
    }
    if (memo[n] != -1) {
        return memo[n];
    }
    int ans = -1;
    for (int i = 1; i < n; i++) {
        // 当前数i可以选择拆或者不拆
        // 不拆，则为 i * (n - i), 拆则为 i * integerBreak(n - i)
        ans = Math.max(ans, Math.max(i * (n - i), i * dfs(n - i, memo)));
    }
    memo[n] = ans;
    return ans;
}
```

当然，我们可以改为状态机dp，我们可以定义状态转移方程

![image-20261122235808822](https://cdn.fengxianhub.top/resources-master/image-20261122235808822.png)

```java
public int integerBreak(int n) {
    int[] dp = new int[n + 1];
    dp[2] = 1;                          // 基础情况
    for (int i = 3; i <= n; i++) {      // 从 3 开始算到 n
        for (int j = 1; j < i; j++) {   // 枚举拆出的 j
            // j 不拆；i-j 可拆可不拆，取 max
            dp[i] = Math.max(dp[i], j * Math.max(i - j, dp[i - j]));
        }
    }
    return dp[n];
}
```

## [152. 乘积最大子数组](https://leetcode.cn/problems/maximum-product-subarray/)

这道题一上来，容易列出下面的状态转移方程，其实是不对的，因为会把负数搞丢，比如`[-2, 3, -4]`，当i=2的时候，计算的是`max(-2, 3, -6)`，得到答案为3，这是不对的

```java
// dp[1] = nums[0]
// dp[2] = max(dp[1], nums[1], dp[0] * nums[1])
// dp[3] = max(dp[2], nums[2], dp[2] * nums[2])
// dp[n] = max(dp[n-1], nums[n-1], dp[n-1]] * nums[n-1]])
public int maxProduct(int[] nums) {
    int[] dp = new int[nums.length + 1];
    dp[1] = nums[0];
    for (int i = 2; i <= nums.length; i++) {
        dp[i] = Math.max(dp[i-1], Math.max(nums[i-1], dp[i-1] * nums[i-1]));
    }
    return dp[nums.length];
}
```

正确思路是，还得维护最小值

- `maxDp[i]`：以 `nums[i]` **结尾**的最大乘积
- `minDp[i]`：以 `nums[i]` **结尾**的最小乘积

```java
maxDp[i] = max(nums[i-1], maxDp[i-1]*nums[i-1], minDp[i-1]*nums[i-1])
minDp[i] = min(nums[i-1], maxDp[i-1]*nums[i-1], minDp[i-1]*nums[i-1])
ans = max(ans, maxDp[i])
```

| i    | nums[i-1] | maxDp[i-1] | minDp[i-1] | 候选（x, max×x, min×x） | maxDp[i] | minDp[i] | ans    |
| :--- | :-------- | :--------- | :--------- | :---------------------- | :------- | :------- | :----- |
| 1    | -2        | —          | —          | 初始化                  | **-2**   | **-2**   | -2     |
| 2    | 3         | -2         | -2         | (3, -6, -6)             | **3**    | **-6**   | 3      |
| 3    | -4        | 3          | -6         | (-4, -12, 24)           | **24**   | **-12**  | **24** |

```java
public int maxProduct(int[] nums) {
    int[] maxDp = new int[nums.length + 1];
    int[] minDp = new int[nums.length + 1];
    maxDp[0] = nums[0];
    minDp[0] = nums[0];
    int ans = nums[0];
    for (int i = 1; i < nums.length; i++) {
        int x = nums[i];
        maxDp[i] = Math.max(x, Math.max(maxDp[i - 1] * x, minDp[i - 1] * x));
        minDp[i] = Math.min(x, Math.min(maxDp[i - 1] * x, minDp[i - 1] * x));
        ans = Math.max(ans, maxDp[i]);
    }
    return ans;
}
```

## [70. 爬楼梯](https://leetcode.cn/problems/climbing-stairs/)

```java
// dp[n] = dp[n-1] + dp[n-2]
public int climbStairs(int n) {
    if (n < 3) {
        return n;
    }
    int[] dp = new int[n + 1];
    dp[1] = 1;
    dp[2] = 2;
    for (int i = 3; i <= n; i++) {
        dp[i] = dp[i - 1] + dp[i - 2];
    }
    return dp[n];
}

// 递归的方式
public int climbStairs(int n) {
    int[] memo = new int[n + 1];
    Arrays.fill(memo, -1);
    return climbStairs(n, memo);
}

public int climbStairs(int n, int[] memo) {
    if (n < 3) {
        return n;
    }
    if (memo[n] != -1) {
        return memo[n];
    }
    int ans = climbStairs(n - 1, memo) + climbStairs(n - 2, memo);
    memo[n] = ans;
    return ans;
}
```



# 线性 DP

## 字串和编辑距离

![image-20240121213636561](https://cdn.fengxianhub.top/resources-master/image-20240121213636561.png)

![image-20240121214020438](https://cdn.fengxianhub.top/resources-master/image-20240121214020438.png)

![image-20240121214718110](https://cdn.fengxianhub.top/resources-master/image-20240121214718110.png)

改成递推

![image-20240121223044278](https://cdn.fengxianhub.top/resources-master/image-20240121223044278.png)

### [1143. 最长公共子序列](https://leetcode.cn/problems/longest-common-subsequence/)

递归+记忆化搜索 golang 的会超时

```go
func longestCommonSubsequence(text1 string, text2 string) int {
    var (
        n, m = len(text1), len(text2)
        dfs func(i, j int) int
        memo = make([][]int, n)
    )

    for index := range memo {
        memo[index] = make([]int, m)
    }

    dfs = func(i, j int) int {
        if i < 0 || j < 0 {
            return 0
        }
        if memo[i][j] != 0 {
            return memo[i][j]
        }
        if text1[i] == text2[j] {
            return dfs(i - 1, j - 1) + 1
        }
        memo[i][j] = max(dfs(i - 1, j), dfs(i, j - 1))
        return memo[i][j]
    }

    return dfs(n - 1, m - 1)
}
```

改成递推

```go
func longestCommonSubsequence(text1 string, text2 string) int {
    var (
        n, m = len(text1), len(text2)
        dp = make([][]int, n + 1)
    )

    for index := range dp {
        dp[index] = make([]int, m + 1)
    }

    for i, x := range text1 {
        for j, y := range text2 {
            if x == y {
                dp[i + 1][j + 1] = dp[i][j] + 1
            } else {
                dp[i + 1][j + 1] = max(dp[i][j + 1], dp[i + 1][j])
            }
        }
    }

    return dp[n][m]
}
```

改成滚动数组

```go
func longestCommonSubsequence(s, t string) int {
    n, m := len(s), len(t)
    f := [2][]int{make([]int, m+1), make([]int, m+1)}
    for i, x := range s {
        for j, y := range t {
            if x == y {
                f[(i+1)%2][j+1] = f[i%2][j] + 1
            } else {
                f[(i+1)%2][j+1] = max(f[i%2][j+1], f[(i+1)%2][j])
            }
        }
    }
    return f[n%2][m]
}

func max(a, b int) int { if a < b { return b }; return a }
```

用一个数组优化下

```go
func longestCommonSubsequence(s, t string) int {
    m := len(t)
    f := make([]int, m+1)
    for _, x := range s {
        pre := 0 // f[0]
        for j, y := range t {
            if x == y {
                f[j+1], pre = pre+1, f[j+1]
            } else {
                pre = f[j+1]
                f[j+1] = max(f[j+1], f[j])
            }
        }
    }
    return f[m]
}
```

### [72. 编辑距离](https://leetcode.cn/problems/edit-distance/)

![image-20240129232421701](https://cdn.fengxianhub.top/resources-master/image-20240129232421701.png)

```python
class Solution:
    def minDistance(self, word1: str, word2: str) -> int:
        n = len(word1)
        m = len(word2)
        @cache
        def dfs(i, j):
            if i < 0:
                return j + 1
            if j < 0:
                return i + 1
            if word1[i] == word2[j]:
                return dfs(i - 1, j - 1)
            return min(dfs(i - 1, j), dfs(i, j - 1), dfs(i - 1, j - 1)) + 1

        return dfs(n - 1, m - 1)
```

改成递推

```python

```

## 子序列问题

![image-20240130232739810](https://cdn.fengxianhub.top/resources-master/image-20240130232739810.png)

### [300. 最长递增子序列](https://leetcode.cn/problems/longest-increasing-subsequence/)

两种思路

- 选或不选：为了比大小，需要知道上一个选的数字
- 枚举选哪个：比较当前选的数字和下一个要选的数字

```python
class Solution:
    def lengthOfLIS(self, nums: List[int]) -> int:
        n = len(nums)
        @cache
        def dfs(i):
            res = 0
            for j in range(i):
                if nums[j] < nums[i]:
                    res = max(res, dfs(j))
            return res + 1
        return max(dfs(i) for i in range(n))
```

# 回溯

回溯就是for循环里进行递归

![image-20260908005427852](https://cdn.fengxianhub.top/resources-master/image-20260908005427852.png)

## 子集型回溯

回溯的时间复杂度是指数级别的

### [17. 电话号码的字母组合](https://leetcode.cn/problems/letter-combinations-of-a-phone-number/)

```go
func letterCombinations(digits string) (result []string) {
    var n = len(digits)
    if n == 0 {
        return nil
    }

    var mapping = [...]string{"", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"}

    var (
        dfs func(i int)
        path = make([]byte, n)
    )

    dfs = func(i int) {
        if i == n {
            result = append(result, string(path))
            return
        }

        for _, value := range mapping[digits[i]-'0'] {
            path[i] = byte(value)
            dfs(i + 1)
        }
    }
    dfs(0)
    return
}
```

```java
    String[] mapping = {"", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"};
    List<String> strResultList = new ArrayList<>();
    String[] strPathList = new String[]{};

    public List<String> letterCombinations(String digits) {
        strPathList = new String[digits.length()];
        dfsForLetterCombinations(digits, digits.length(), 0);
        return strResultList;
    }

    private void dfsForLetterCombinations(String digits, int cnt, int n) {
        if (n == cnt) {
            strResultList.add(combine(strPathList));
            return;
        }
        // 注意这里遍历的是号码字符串 (abc)
        String rawData = mapping[Integer.parseInt(digits.toCharArray()[n] + "")];
        for (char ch : rawData.toCharArray()) {
            strPathList[n] = ch + "";
            dfsForLetterCombinations(digits, cnt, n + 1);
        }
    }

    private String combine(String[] strArr) {
        StringBuilder sb = new StringBuilder();
        for (String str : strArr) {
            sb.append(str);
        }
        return sb.toString();
    }
```



回溯分为：

- 子集型回溯
- 组合型
- 排列型

下面是第一种子集型，一般会涉及到选与不选的情况

![image-20231229010348097](https://cdn.fengxianhub.top/resources-master/image-20231229010348097.png)

选与不选我们可以看下面的题

### [LCR 079. 子集](https://leetcode.cn/problems/TVdhkn/)

```go
func subsets(nums []int) (result [][]int) {
    var n = len(nums)
    if n == 0 {
        return nil
    }

    var (
        dfs func(i int)
        path = make([]int, 0)
    )

    dfs = func(i int) {
        if i == n {
            back := make([]int, len(path))
            copy(back, path)
            result = append(result, back)
            return
        }

        // 不选 直接递归
        dfs(i + 1)

        // 选
        path = append(path, nums[i])

        dfs(i + 1)

        // 回溯 恢复现场
        path = path[:len(path) - 1]
    }
    dfs(0)
    return
}
```

```java
List<List<Integer>> resultList = new ArrayList<>();
List<Integer> pathList = new ArrayList<>();

public List<List<Integer>> subsets(int[] nums) {
    dfs(nums, 0);
    return resultList;
}

private void dfs(int[] nums, int n) {
    if (n == nums.length) {
        resultList.add(new ArrayList<>(pathList));
        return;
    }
    // 选
    pathList.add(nums[n]);
    dfs(nums, n + 1);
    // 恢复现场
    pathList.remove(pathList.size() - 1);
    // 不选
    dfs(nums, n + 1);
}
```



上述时间复杂度为`O(2^n * n)`

还有一种思路是必须选一个数

```go
func subsets(nums []int) (result [][]int) {
    var n = len(nums)
    if n == 0 {
        return nil
    }

    var (
        dfs func(i int)
        path = make([]int, 0)
    )

    dfs = func(i int) {
        back := make([]int, len(path))
        copy(back, path)
        result = append(result, back)

        // if i == n {
        //     return
        // }

        // // 不选 直接递归
        // dfs(i + 1)

        for j := i; j < n; j++ {
            // 选
            path = append(path, nums[j])
            dfs(j + 1)
            // 回溯 恢复现场
            path = path[:len(path) - 1]
        }
    }
    dfs(0)
    return
}
```

我们再来看一题

### [131. 分割回文串](https://leetcode.cn/problems/palindrome-partitioning/)

![image-20240111221641466](https://cdn.fengxianhub.top/resources-master/image-20240111221641466.png)

```go
func partition(s string) (result [][]string) {
	n := len(s)
	path := make([]string, 0)

	var dfs func(i int)
	dfs = func(i int) {
		if i == n {
			tmp := make([]string, len(path))
			copy(tmp, path)
			result = append(result, tmp)
			return
		}
		for j := i; j < n; j++ {
			t := s[i : j+1]
			if t == reverse(t) {
				path = append(path, t)
				dfs(j + 1)
				path = path[:len(path)-1]
			}
		}
	}

	dfs(0)
	return
}

func reverse(s string) string {
	b := []byte(s)
	for l, r := 0, len(b)-1; l < r; l, r = l+1, r-1 {
		b[l], b[r] = b[r], b[l]
	}
	return string(b)
}
```

### [77. 组合](https://leetcode.cn/problems/combinations/)

组合型回溯可以进行剪枝

```go
func combine(n int, k int) (result [][]int) {
	var (
        path = make([]int, 0)
        dfs func(i int)
    )
    dfs = func(i int) {
        if len(path) == k {
            tmp := make([]int, len(path))
            copy(tmp, path)
            result = append(result, tmp)
            return
        }
        for j := i; j > 0; j-- {
            path = append(path, j)
            dfs(j-1)
            path = path[: len(path) - 1]
        }
    }
    dfs(n)
	return
}
```

## 排列型回溯

### [46. 全排列](https://leetcode.cn/problems/permutations/)

和组合型回溯不一样的时，在排列型回溯中，可以再次选择之前路径的元素

![image-20240114221325409](https://cdn.fengxianhub.top/resources-master/image-20240114221325409.png)

例如下面选择了`[1, 2]`后还可以选择`[2, 1]`

我们可以用回溯三问来构造这个问题

![image-20240114221437819](https://cdn.fengxianhub.top/resources-master/image-20240114221437819.png)

```go
func permute(nums []int) (result [][]int) {
    var (
        n = len(nums)
        path = make([]int, n)
        dfs  func(i int, s []int)
    )

    dfs = func(i int, s []int) {
        if i == n {
            tmp :=  make([]int, n)
            copy(tmp, path)
            result = append(result, tmp)
            return
        }

        for _, value := range s {
            path[i] = value
            dfs(i + 1, RemoveElement(s, value))
        }
        return
    }
    dfs(0, nums)
    return
}

func RemoveElement(slice []int, num int) []int {
    var result []int

    for _, value := range slice {
        if value != num {
            result = append(result, value)
        }
    }

    return result
}
```

```java
List<List<Integer>> resultList = new ArrayList<>();
List<Integer> pathList = new ArrayList<>();

public List<List<Integer>> permute(int[] nums) {
    dfsForPermute(nums);
    return resultList;
}

private void dfsForPermute(int[] nums) {
    if (nums.length == 0) {
        resultList.add(new ArrayList<>(pathList));
        return;
    }
    for (int num : nums) {
        // 选
        pathList.add(num);
        dfsForPermute(removeElement(nums, num));
        pathList.remove(pathList.size() - 1);
    }
}

private int[] removeElement(int[] nums, int n) {
    int[] newNums = new int[nums.length - 1];
    int index = 0;
    for (int num : nums) {
        if (num != n) {
            newNums[index++] = num;
        }
    }
    return newNums;
}
```

> 时间复杂度：全排列的时间复杂度是`e * n!`向下取整（可以通过泰勒展开式求出），用大 O 记法为`O(n!)`，但是这里还多了一个`copy`，所以就是`O(n! * n)`
>
> 空间复杂度：o(n)

### [51. N 皇后](https://leetcode.cn/problems/n-queens/)

```python
class Solution:
    def solveNQueens(self, n: int) -> List[List[str]]:
        ans = []
        col = [0] * n

        # def valid(r, c):
        #     for R in range(r):
        #         C = col[R]
        #         # 45°和135°是不是连线了
        #         if r+c == R+C or r-c == R-C:
        #             return False
        #     return True
        def dfs(r, s):
            if r == n:
                ans.append(['.'*c + 'Q' + '.'*(n-1-c) for c in col])
                return

            for c in s:
                # if valid(r, c):
                if all(r+c != R+col[R] and r-c != R-col[R] for R in range(r)):
                    col[r] = c
                    dfs(r+1, s-{c})
        dfs(0, set(range(n)))
        return ans
```

> 时间复杂度：`o(n^2 * n!)`
>
> 空间复杂度：o(n)

还可以再优化一下

![image-20240114230630891](https://cdn.fengxianhub.top/resources-master/image-20240114230630891.png)

```python
class Solution:
    def solveNQueens(self, n: int) -> List[List[str]]:
        ans = []
        col = [0] * n
        on_path = [False] * n
        m = 2*n -1
        diag1 = [False] * m
        diag2 = [False] * m
        def dfs(r):
            if r == n:
                ans.append(['.'*c + 'Q' + '.'*(n-1-c) for c in col])
                return

            for c in range(n):
                # 在py中数组负数索引也可以访问，其他语言diag2[r-c]这里可能会出现负数
                if not on_path[c] and not diag1[r+c] and not diag2[r-c]:
                    col[r] = c
                    on_path[c] = diag1[r+c] = diag2[r-c] = True
                    dfs(r+1)
                    on_path[c] = diag1[r+c] = diag2[r-c] = False
        dfs(0)
        return ans
```

> 时间复杂度：`o(n * n!)`
>
> 空间复杂度：o(n)

### [52. N 皇后 II](https://leetcode.cn/problems/n-queens-ii/)

```python
class Solution:
    def totalNQueens(self, n: int) -> int:
        ans = 0
        col = [0] * n

        # def valid(r, c):
        #     for R in range(r):
        #         C = col[R]
        #         # 45°和135°是不是连线了
        #         if r+c == R+C or r-c == R-C:
        #             return False
        #     return True
        def dfs(r, s):
            if r == n:
                nonlocal ans
                ans += 1
                return

            for c in s:
                # if valid(r, c):
                if all(r+c != R+col[R] and r-c != R-col[R] for R in range(r)):
                    col[r] = c
                    dfs(r+1, s-{c})
        dfs(0, set(range(n)))
        return ans
```

# 贪心

## [135. 分发糖果](https://leetcode.cn/problems/candy/)

```go
func candy(ratings []int) int {
	var (
		n       = len(ratings)
		candies = make([]int, n)
	)
	candies[0] = 1
	// 从左到右贪心 糖果变成 1 1 2
	for i := 1; i < n; i++ {
		if ratings[i] > ratings[i-1] {
			candies[i] = candies[i-1] + 1
		} else {
			candies[i] = 1
		}
	}
	// 从右往左贪心 2 1 2
	for i := n - 2; i >= 0; i-- {
		if ratings[i] > ratings[i+1] && candies[i] <= candies[i+1] {
			candies[i] = candies[i+1] + 1
		}
	}
	var sum = 0
	for _, value := range candies {
		sum += value
	}
	return sum
}
```

> 贪心算法（Greedy Algorithm）是一种基于贪心策略的算法思想。贪心策略的核心思想是，在每一步选择中都选择当前状态下的最优解，以期望最终获得全局最优解。
>
> 在解决问题时，贪心算法每次选择局部最优解，不考虑该选择对未来的影响，并且认为通过一系列局部最优解的选择，可以达到全局最优解。贪心算法通常适用于满足"最优子结构"和"贪心选择性质"的问题。
>
> "最优子结构"指的是问题的最优解包含了子问题的最优解。也就是说，通过解决子问题的最优解，可以得到原问题的最优解。
>
> "贪心选择性质"指的是贪心算法通过局部最优解的选择，期望最终得到全局最优解。这意味着在每一步的选择中，贪心算法选择当前最优的解决方案，而不考虑其他选择所带来的影响。
>
> 在解决问题时，贪心算法不保证能够得到全局最优解，因为它没有考虑所有可能的解决方案。但在一些问题中，贪心算法能够给出近似最优解或者满足问题要求的解。
>
> 在分发糖果的问题中，贪心算法的思路是先从左到右遍历一次评分数组，保证相邻两个孩子评分更高的孩子获得更多的糖果；然后再从右到左遍历一次评分数组，确保相邻两个孩子评分更高的孩子获得更多的糖果。通过贪心策略，每次都选择当前最优解，最终得到满足要求的最少糖果数目。



## [1432. 改变一个整数能得到的最大差值](https://leetcode.cn/problems/max-difference-you-can-get-from-changing-an-integer/)

解题思路：

1. 找最大值：从左往右贪心，找第一个小于9的数字，然后全部替换
2. 找最小值：从左往右贪心，如果第一位大于1，则全局替换该数字为1，否则往后找第一位大于0的数字全局替换为0

```go
func maxDiff(num int) int {
	var numStr = strconv.Itoa(num)
	maxNum := fetchMaxNum(num, numStr)
	minNum := fetchMinNum(num, numStr)
	return maxNum - minNum
}

func fetchMaxNum(num int, numStr string) int {
	for index := range numStr {
		cnt := mustParseInt(string(numStr[index]))
		if cnt < 9 && index < len(numStr) {
			replaceAll := strings.ReplaceAll(numStr, string(numStr[index]), "9")
			return mustParseInt(replaceAll)
		}
	}
	return num
}

func fetchMinNum(num int, numStr string) int {
	// 如果第一位大于1，替换为1
	if mustParseInt(string(numStr[0])) > 1 {
		replaceAll := strings.ReplaceAll(numStr, string(numStr[0]), "1")
		return mustParseInt(replaceAll)
	}
	// 第一位不为1，则替换后面的为0
	for index := range numStr {
		cnt := mustParseInt(string(numStr[index]))
		if index > 0 && cnt > 1 && index < len(numStr) {
			replaceAll := strings.ReplaceAll(numStr, string(numStr[index]), "0")
			return mustParseInt(replaceAll)
		}
	}
	return num
}

func mustParseInt(str string) int {
	num, err := strconv.Atoi(str)
	if err != nil {
		return 0
	}
	return num
}
```



## [55. 跳跃游戏](https://leetcode.cn/problems/jump-game/)

dfs + 记忆化搜索会超时

时间复杂度 （O(n²)）

```java
public boolean canJump(int[] nums) {
    isVisited = new boolean[nums.length];
    dfs(nums, 0);
    return ans;
}

private boolean ans = false;
private boolean[] isVisited;

private void dfs(int[] nums, int index) {
    if (index >= nums.length - 1) {
        ans = true;
        return;
    }
    if (isVisited[index]) {
        return;
    }
    isVisited[index] = true;
    for (int i = 1; i <= nums[index]; i++) {
        dfs(nums, index + i);
    }
}
```

贪心

```java
public boolean canJump(int[] nums) {
    int maxReach = 0;
    for (int i = 0; i < nums.length - 1; i++) {
        if (i > maxReach) {
            return false;
        }
        maxReach = Math.max(maxReach, nums[i] + i);
        if (maxReach >= nums.length - 1) {
            return true;
        }
    }
    return maxReach >= nums.length - 1;
}
```

## [45. 跳跃游戏 II](https://leetcode.cn/problems/jump-game-ii/)

从左往右贪心

```java
public int jump(int[] nums) {
    int cnt = 0;
    int index = nums.length - 1;
    while (index > 0) {
        for (int i = 0; i < index; i++) {
            if (i + nums[i] < index) {
                continue;
            }
            index = i;
            cnt++;
        }
    }
    return cnt;
}
```

## [1306. 跳跃游戏 III](https://leetcode.cn/problems/jump-game-iii/)

思路是BFS

```java
public boolean canReach(int[] arr, int start) {
    Queue<Integer> q = new LinkedList<>();
    q.offer(start);
    boolean[] visited = new boolean[arr.length];
    visited[start] = true;
    while (!q.isEmpty()) {
        Integer index = q.poll();
        // i + arr[i] 或者 i - arr[i]
        int r = index + arr[index];
        int l = index - arr[index];
        if ((r < arr.length && arr[r] == 0) || (l >= 0 && arr[l] == 0)) {
            return true;
        }
        // 找过的就不放进去了
        if (r < arr.length && !visited[r]) {
            q.offer(r);
            visited[r] = true;
        }
        if (l >= 0 && !visited[l]) {
            q.offer(l);
            visited[l] = true;
        }
    }
    return false;
}
```





# 反悔贪心

## [LCP 30. 魔塔游戏](https://leetcode.cn/problems/p0NxJO/)

这个题还没做过 mark 一下

# 背包问题

## [322. 零钱兑换](https://leetcode.cn/problems/coin-change/)

```go
func coinChange(coins []int, amount int) int {
    // 初始化 dp 数组
    dp := make([]int, amount+1)
    for i := 1; i <= amount; i++ {
        dp[i] = math.MaxInt32
    }

    // 动态规划计算最少硬币个数
    for i := 1; i <= amount; i++ {
        for _, coin := range coins {
            if i-coin >= 0 && dp[i-coin] != math.MaxInt32 {
                dp[i] = min(dp[i], dp[i-coin]+1)
            }
        }
    }

    if dp[amount] == math.MaxInt32 {
        return -1
    }

    return dp[amount]
}

func min(a, b int) int {
    if a < b {
        return a
    }
    return b
}
```

## [2140. 解决智力问题](https://leetcode.cn/problems/solving-questions-with-brainpower/)

```go
func mostPoints(questions [][]int) int64 {
	var (
		n = len(questions)
		dfs func(i int) int64
        memo = make([]int64, n)
	)

    for i := range memo {
		memo[i] = -1
	}

	dfs = func(i int) (res int64) {
		if i >= n {
			return
		}

        if memo[i] != -1 {
			return memo[i]
		}

		memo[i] = max(dfs(i + questions[i][1] + 1) + int64(questions[i][0]), dfs(i + 1))

        return memo[i] 
	}

	return dfs(0)
}
```

# 图算法

## Floyd 算法

## [100156. 转换字符串的最小成本 I](https://leetcode.cn/problems/minimum-cost-to-convert-string-i/)

```go

```

## [1334. 阈值距离内邻居最少的城市](https://leetcode.cn/problems/find-the-city-with-the-smallest-number-of-neighbors-at-a-threshold-distance/)

# 二叉树

## [106. 从中序与后序遍历序列构造二叉树](https://leetcode.cn/problems/construct-binary-tree-from-inorder-and-postorder-traversal/)

![image-20240222000956335](https://cdn.fengxianhub.top/resources-master/image-20240222000956335.png)

```go
func buildTree(inorder, postorder []int) *TreeNode {
	n := len(postorder)
	if n == 0 { // 空节点
		return nil
	}
	leftSize := slices.Index(inorder, postorder[n-1]) // 左子树的大小
	left := buildTree(inorder[:leftSize], postorder[:leftSize])
	right := buildTree(inorder[leftSize+1:], postorder[leftSize:n-1])
	return &TreeNode{postorder[n-1], left, right}
}
```

## [236. 二叉树的最近公共祖先](https://leetcode.cn/problems/lowest-common-ancestor-of-a-binary-tree/)

可以先分类讨论

![236.png](https://cdn.fengxianhub.top/resources-master/1681546069-BZfraI-236.png)

```go
 func lowestCommonAncestor(root, p, q *TreeNode) *TreeNode {
    if root == nil || root == p || root == q {
        return root
    }
    left := lowestCommonAncestor(root.Left, p, q)
    right := lowestCommonAncestor(root.Right, p, q)
    // 如果左右都有 说明单前节点比他们都高
    if left != nil && right != nil {
        return root
    }
    if left != nil {
        return left
    }
    return right
}
```

## [235. 二叉搜索树的最近公共祖先](https://leetcode.cn/problems/lowest-common-ancestor-of-a-binary-search-tree/)

```go
func lowestCommonAncestor(root, p, q *TreeNode) *TreeNode {
	// 由题意可得 当前节点肯定不会是空间点
    x := root.Val
    if p.Val < x && q.Val < x {
        return lowestCommonAncestor(root.Left, p, q)
    }

    if p.Val > x && q.Val > x {
        return lowestCommonAncestor(root.Right, p, q)
    }

    return root
}
```

## [96. 不同的二叉搜索树](https://leetcode.cn/problems/unique-binary-search-trees/)

dfs + 记忆化搜索

```java
public int numTrees(int n) {
    memo = new int[n+1];
    return dfs(n);
}

private int[] memo;

private int dfs(int n) {
    if (n <= 1) {
        return 1;
    }
    if (memo[n] != 0) {
        return memo[n];
    }
    int total = 0;
    for (int i = 0; i < n; i++) {
        int left = dfs(i); 			// 向左：左子树 i 个节点有几种
        int right = dfs(n - i - 1); // 向右：右子树 n-1 - i 个节点有几种
        total += left * right;  	// 组合：乘法原理
    }
    memo[n] = total;
    return total;
}
```

改成递推

```java
public int numTrees(int n) {
    int[] dp = new int[n + 2];
    dp[0] = 1; // 乘法组合里用作单位元
    dp[1] = 1;
    for (int k = 2; k <= n; k++) {
        int total = 0;
        // 递归 dfs(i) * dfs(n-i+1)
        for (int i = 0; i < k; i++) {
            total += dp[i] * dp[k-i-1];
        }
        dp[k] = total;
    }
    return dp[n];
}
```





# 二分查找

二分查找有很多种写法

- 闭区间
- 开区间
- 半闭半开

```go
// lowerBound 返回最小的满足 nums[i] >= target 的 i
// 如果数组为空，或者所有数都 < target，则返回 len(nums)
// 要求 nums 是非递减的，即 nums[i] <= nums[i + 1]

// 闭区间写法
func lowerBound(nums []int, target int) int {
    left, right := 0, len(nums)-1 // 闭区间 [left, right]
    for left <= right {           // 区间不为空
        // 循环不变量：
        // nums[left-1] < target
        // nums[right+1] >= target
        mid := left + (right-left)/2
        if nums[mid] < target {
            left = mid + 1 // 范围缩小到 [mid+1, right]
        } else {
            right = mid - 1 // 范围缩小到 [left, mid-1]
        }
    }
    return left
}

// 左闭右开区间写法
func lowerBound2(nums []int, target int) int {
    left, right := 0, len(nums) // 左闭右开区间 [left, right)
    for left < right {          // 区间不为空
        // 循环不变量：
        // nums[left-1] < target
        // nums[right] >= target
        mid := left + (right-left)/2
        if nums[mid] < target {
            left = mid + 1 // 范围缩小到 [mid+1, right)
        } else {
            right = mid // 范围缩小到 [left, mid)
        }
    }
    return left // 返回 left 还是 right 都行，因为循环结束后 left == right
}

// 开区间写法 相当于返回插入位置（即第一个大于等于目标元素的位置）
// [35. 搜索插入位置](https://leetcode.cn/problems/search-insert-position/)
func lowerBound3(nums []int, target int) int {
    left, right := -1, len(nums) // 开区间 (left, right)
    for left+1 < right {         // 区间不为空
        // 循环不变量：
        // nums[left] < target
        // nums[right] >= target
        mid := left + (right-left)/2
        if nums[mid] < target {
            left = mid // 范围缩小到 (mid, right)
        } else {
            right = mid // 范围缩小到 (left, mid)
        }
    }
    return right
}
```

## [34. 在排序数组中查找元素的第一个和最后一个位置](https://leetcode.cn/problems/find-first-and-last-position-of-element-in-sorted-array/)

```go

```

# [543. 二叉树的直径](https://leetcode.cn/problems/diameter-of-binary-tree/)

```go
func diameterOfBinaryTree(root *TreeNode) (ans int) {
	var dfs func(*TreeNode) int
	dfs = func(root *TreeNode) int {
		if root == nil {
            // 对于叶子来说，链长就是 -1+1=0
			return -1
		}
		lLen := dfs(root.Left) + 1
		rLen := dfs(root.Right) + 1
		ans = max(ans, lLen+rLen)
		return max(lLen, rLen)
	}
	dfs(root)
	return
}
```

# [124. 二叉树中的最大路径和](https://leetcode.cn/problems/binary-tree-maximum-path-sum/)

```go

```



# 滑动窗口

## [3101. 交替子数组计数](https://leetcode.cn/problems/count-alternating-subarrays/)



## [3208. 交替组 II](https://leetcode.cn/problems/alternating-groups-ii/)



## [930. 和相同的二元子数组](https://leetcode.cn/problems/binary-subarrays-with-sum/)

```java
// 解法1，前缀和 时间复杂度O(n)
public int numSubarraysWithSum(int[] nums, int goal) {
    int[] s = new int[nums.length + 1];
    s[0] = 0;
    for (int i = 0; i < nums.length; i++) {
        s[i+1] = s[i] + nums[i];
    }
    int result = 0;
    Map<Integer, Integer> map = new HashMap<>(nums.length + 1, 1);
    for (int sj : s) {
        result += map.getOrDefault(sj - goal, 0);
        map.merge(sj, 1, Integer::sum);
    }
    return result;
}

// 由于本地没有负数，所以可以用滑动窗口完成
public int numSubarraysWithSum(int[] nums, int goal) {
    int ans = 0;
    int sum1 = 0, sum2 = 0;
    int left1 = 0, left2 = 0;

    for (int i = 0; i < nums.length; i++) {
        sum1 += nums[i];
        while (left1 <= i && sum1 >= goal) { // 避免 goal = 0 的情况下标越界
            sum1 -= nums[left1];
            left1++;
        }
        ans += left1; // 先加上 >= goal 的子数组个数

        sum2 += nums[i];
        while (sum2 > goal) {
            sum2 -= nums[left2];
            left2++;
        }
        ans -= left2; // 再减去 > goal 的，剩下的就是 = goal 的
    }

    return ans;
}
```



# 其他

## [146. LRU 缓存](https://leetcode.cn/problems/lru-cache/)

java 版本的比较简单，就是`LinkedHashMap`中使用 hashMap 维护节点快速插入寻找，使用双向链表维护顺序

> 简单介绍 LinkedHashMap（跟题目有关的知识点）
> HashMap 大家都清楚，底层是 数组 + 红黑树 + 链表 （不清楚也没有关系），同时其是无序的，而 LinkedHashMap 刚好就比 HashMap 多这一个功能，就是其提供 有序，并且，LinkedHashMap 的有序可以按两种顺序排列，一种是按照插入的顺序，一种是按照 读取 的顺序（这个题目的示例就是告诉我们要按照读取的顺序进行排序），而其内部是靠 建立一个双向链表 来维护这个顺序的，在每次插入、删除后，都会调用一个函数来进行 双向链表的维护 ，准确的来说，是有三个函数来做这件事，这三个函数都统称为 回调函数 ，这三个函数分别是：
>
> void afterNodeAccess(Node<K,V> p) { }
> 其作用就是在访问元素之后，将该元素放到双向链表的尾巴处(所以这个函数只有在按照读取的顺序的时候才会执行)，之所以提这个，是建议大家去看看，如何优美的实现在双向链表中将指定元素放入链尾！
> void afterNodeRemoval(Node<K,V> p) { }
> 其作用就是在删除元素之后，将元素从双向链表中删除，还是非常建议大家去看看这个函数的，很优美的方式在双向链表中删除节点！
> void afterNodeInsertion(boolean evict) { }
> 这个才是我们题目中会用到的，在插入新元素之后，需要回调函数判断是否需要移除一直不用的某些元素！
> 其次，我再介绍一下 LinkedHashMap 的构造函数！
> 其主要是两个构造方法，一个是继承 HashMap ，一个是可以选择 accessOrder 的值(默认 false，代表按照插入顺序排序)来确定是按插入顺序还是读取顺序排序

```java
class LRUCache extends LinkedHashMap<Integer, Integer>{
    private int capacity;

    public LRUCache(int capacity) {
        super(capacity, 0.75F, true);
        this.capacity = capacity;
    }

    public int get(int key) {
        return super.getOrDefault(key, -1);
    }

    // 这个可不写
    public void put(int key, int value) {
        super.put(key, value);
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<Integer, Integer> eldest) {
        return size() > capacity;
    }
}
```

golang

```go
type LRUCache struct {
    capacity int
    cache    map[int]*Node
    head     *Node
    tail     *Node
}

type Node struct {
    key   int
    value int
    prev  *Node
    next  *Node
}

func Constructor(capacity int) LRUCache {
    head := &Node{}
    tail := &Node{}
    head.next = tail
    tail.prev = head

    return LRUCache{
        capacity: capacity,
        cache:    make(map[int]*Node),
        head:     head,
        tail:     tail,
    }
}

func (this *LRUCache) Get(key int) int {
    if node, ok := this.cache[key]; ok {
        this.moveToHead(node)
        return node.value
    }
    return -1
}

func (this *LRUCache) Put(key int, value int) {
    if node, ok := this.cache[key]; ok {
        node.value = value
        this.moveToHead(node)
    } else {
        newNode := &Node{
            key:   key,
            value: value,
        }
        this.cache[key] = newNode
        this.addToHead(newNode)
        if len(this.cache) > this.capacity {
            removedNode := this.removeTail()
            delete(this.cache, removedNode.key)
        }
    }
}

func (this *LRUCache) addToHead(node *Node) {
    node.prev = this.head
    node.next = this.head.next
    this.head.next.prev = node
    this.head.next = node
}

func (this *LRUCache) removeNode(node *Node) {
    node.prev.next = node.next
    node.next.prev = node.prev
}

func (this *LRUCache) moveToHead(node *Node) {
    this.removeNode(node)
    this.addToHead(node)
}

func (this *LRUCache) removeTail() *Node {
    node := this.tail.prev
    this.removeNode(node)
    return node
}
```

带过期时间版本的

```go

// ListNode 双向链表节点
type ListNode[K comparable, V any] struct {
	key  K               // 保存key，方便删除时使用
	data V               // 实际数据
	next *ListNode[K, V] // 下一个节点
	prev *ListNode[K, V] // 上一个节点
	date int64           // 保存的时间戳（毫秒）
}

// Cache LRU缓存，支持过期时间
type Cache[K comparable, V any] struct {
	data map[K]*ListNode[K, V] // 快速查找
	head *ListNode[K, V]       // 虚拟头节点
	tail *ListNode[K, V]       // 虚拟尾节点
	x    int64                 // 过期时间（毫秒）
	lock *sync.RWMutex         // 读写锁
	cap  int64                 // 最大容量
	len  int64                 // 当前长度
}

// New 创建新的缓存实例
// @param x 过期时间，单位秒
// @param cap 最大容量
func New[K comparable, V any](x int, cap int64) *Cache[K, V] {
	head := &ListNode[K, V]{}
	tail := &ListNode[K, V]{}
	
	// 初始化虚拟节点的连接
	head.next = tail
	tail.prev = head
	
	return &Cache[K, V]{
		data: make(map[K]*ListNode[K, V]),
		head: head,
		tail: tail,
		x:    int64(x * 1000), // 转换为毫秒
		lock: new(sync.RWMutex),
		cap:  cap,
		len:  0,
	}
}

// Get 获取缓存数据
func (c *Cache[K, V]) Get(id K) (v V, ok bool) {
	c.lock.RLock()
	node, exists := c.data[id]
	if !exists {
		c.lock.RUnlock()
		var zero V
		return zero, false
	}
	
	// 检查是否过期
	if c.isExpired(node) {
		c.lock.RUnlock()
		// 获取写锁删除过期数据
		c.lock.Lock()
		// 双重检查，防止其他协程已经删除了
		if node, exists := c.data[id]; exists && c.isExpired(node) {
			c.removeNode(node)
			delete(c.data, id)
			c.len--
		}
		c.lock.Unlock()
		var zero V
		return zero, false
	}
	
	// 将节点移动到头部（最近使用）
	c.moveToHead(node)
	c.lock.RUnlock()
	return node.data, true
}

// Put 存入缓存数据
func (c *Cache[K, V]) Put(id K, v V) {
	c.lock.Lock()
	defer c.lock.Unlock()
	
	// 如果key已存在，更新数据
	if node, exists := c.data[id]; exists {
		node.data = v
		node.date = time.Now().UnixMilli()
		c.moveToHead(node)
		return
	}
	
	// 创建新节点
	node := &ListNode[K, V]{
		key:  id,
		data: v,
		date: time.Now().UnixMilli(),
	}
	
	// 添加到缓存
	c.data[id] = node
	c.addToHead(node)
	c.len++
	
	// 如果超过容量，删除最久未使用的节点
	if c.len > c.cap {
		c.evictOldest()
	}
}

// Delete 删除缓存数据
func (c *Cache[K, V]) Delete(id K) bool {
	c.lock.Lock()
	defer c.lock.Unlock()
	
	node, exists := c.data[id]
	if !exists {
		return false
	}
	
	c.removeNode(node)
	delete(c.data, id)
	c.len--
	return true
}

// Clear 清空所有缓存
func (c *Cache[K, V]) Clear() {
	c.lock.Lock()
	defer c.lock.Unlock()
	
	// 清空map
	c.data = make(map[K]*ListNode[K, V])
	
	// 重置链表
	c.head.next = c.tail
	c.tail.prev = c.head
	c.len = 0
}

// Size 获取当前缓存大小
func (c *Cache[K, V]) Size() int64 {
	c.lock.RLock()
	defer c.lock.RUnlock()
	return c.len
}

// Contains 检查key是否存在且未过期
func (c *Cache[K, V]) Contains(id K) bool {
	c.lock.RLock()
	defer c.lock.RUnlock()
	
	node, exists := c.data[id]
	if !exists {
		return false
	}
	
	return !c.isExpired(node)
}

// CleanExpired 清理所有过期的数据
func (c *Cache[K, V]) CleanExpired() int64 {
	c.lock.Lock()
	defer c.lock.Unlock()
	
	cleaned := int64(0)
	// 遍历所有节点，删除过期的
	for key, node := range c.data {
		if c.isExpired(node) {
			c.removeNode(node)
			delete(c.data, key)
			c.len--
			cleaned++
		}
	}
	return cleaned
}

// isExpired 检查节点是否过期（需要持有锁）
func (c *Cache[K, V]) isExpired(node *ListNode[K, V]) bool {
	return time.Now().UnixMilli()-node.date > c.x
}

// addToHead 将节点添加到头部（需要持有锁）
func (c *Cache[K, V]) addToHead(node *ListNode[K, V]) {
	node.prev = c.head
	node.next = c.head.next
	c.head.next.prev = node
	c.head.next = node
}

// removeNode 从链表中移除节点（需要持有锁）
func (c *Cache[K, V]) removeNode(node *ListNode[K, V]) {
	node.prev.next = node.next
	node.next.prev = node.prev
	// 清空节点引用，帮助GC
	node.prev = nil
	node.next = nil
}

// moveToHead 将节点移动到头部（需要持有锁）
func (c *Cache[K, V]) moveToHead(node *ListNode[K, V]) {
	c.removeNode(node)
	c.addToHead(node)
}

// evictOldest 删除最久未使用的节点（需要持有锁）
func (c *Cache[K, V]) evictOldest() {
	if c.len == 0 {
		return
	}
	
	// 尾节点的前一个节点是最久未使用的
	node := c.tail.prev
	if node == c.head {
		return
	}
	
	c.removeNode(node)
	delete(c.data, node.key)
	c.len--
}

// GetStats 获取缓存统计信息（调试用）
func (c *Cache[K, V]) GetStats() map[string]interface{} {
	c.lock.RLock()
	defer c.lock.RUnlock()
	
	return map[string]interface{}{
		"size":        c.len,
		"capacity":    c.cap,
		"expire_ms":   c.x,
		"expire_sec":  c.x / 1000,
		"empty":       c.len == 0,
		"full":        c.len >= c.cap,
	}
}

// GetAll 获取所有缓存数据（调试用）
func (c *Cache[K, V]) GetAll() map[K]V {
	c.lock.RLock()
	defer c.lock.RUnlock()
	
	result := make(map[K]V)
	for key, node := range c.data {
		if !c.isExpired(node) {
			result[key] = node.data
		}
	}
	return result
}
```







## [103. 二叉树的锯齿形层序遍历](https://leetcode.cn/problems/binary-tree-zigzag-level-order-traversal/)

```go
func zigzagLevelOrder(root *TreeNode) [][]int {
	if root == nil {
		return nil
	}

	var (
		q      = NewQueue[*TreeNode]()
		result [][]int
		level  int
	)

	q.offer(root)
	for !q.isEmpty() {
		level++
		n := q.size()
		subArr := make([]int, n)
		for i := 0; i < n; i++ {
			element := q.peek()
			subArr[i] = element.Val

			if element.Left != nil {
				q.offer(element.Left)
			}
			if element.Right != nil {
				q.offer(element.Right)
			}
		}

		if level%2 == 0 {
			// 偶数层，反转子数组
			reverse(subArr)
		}

		result = append(result, subArr)
	}

	return result
}

// 反转切片
func reverse(arr []int) {
	left, right := 0, len(arr)-1
	for left < right {
		arr[left], arr[right] = arr[right], arr[left]
		left++
		right--
	}
}

type Queue[T any] struct {
	array []T
	len   int
}

func NewQueue[T any]() *Queue[T] {
	return &Queue[T]{array: make([]T, 0)}
}

func (q *Queue[T]) offer(element ...T) {
	// 1. 添加元素
	q.array = append(q.array, element...)
	q.len += len(element)
}

// 从切片的第一个元素弹出
func (q *Queue[T]) peek() (element T) {
	if q.len < 1 {
		panic("cannot pop empty queue !")
	}
	element = q.array[0]
	// 移除第一个元素
	q.array = q.array[1:]
	q.len--
	return
}

func (q *Queue[T]) isEmpty() bool {
	return q.len == 0
}

func (q *Queue[T]) size() int {
	return q.len
}
```

## [7. 整数反转](https://leetcode.cn/problems/reverse-integer/)

```go
func reverse(x int) int {
    y := 0

    for x !=0{
        if y < math.MinInt32/10 || y > math.MaxInt32/10 {
            return 0
        }
        temp := x%10
        y = y*10+temp
        x /= 10
    }
    return y
}
```

# 双指针&多指针

>     解题思路：使用相向双指针求解，利用数组有序的特点

## [LCR 006. 两数之和 II - 输入有序数组](https://leetcode.cn/problems/kLl5u1/description/)

```go
func twoSum(nums []int, target int) []int {
    var (
        n = len(nums)
        i = 0
        j = n - 1
    )
    sort.Slice(nums, func(i, j int) bool { return nums[i] - nums[j] < 0 })
    for i < j {
        sum := nums[i] + nums[j]
        if sum == target {
            return []int {i, j}
        } else if sum < target {
            i++
        } else if sum > target {
            j--
        }
    }
    return nil
}
```

## [100444. 识别数组中的最大异常值](https://leetcode.cn/problems/identify-the-largest-outlier-in-an-array/description/)

> 两数之和变形(用 map 的解法)

```go
func getLargestOutlier(nums []int) (ans int) {
	// k 存放的数字 v 出现的次数
	m := make(map[int]int)
	var sum = 0
	for _, val := range nums {
		m[val]++
		sum += val
	}
	ans = math.MinInt
	for _, val := range nums {
		// 为了防止(sum-val)/2 == 异常值的情况，防止同一个数选了两次
		m[val]--
		if (sum - val) % 2 == 0 && m[(sum-val)/2] > 0 {
			ans = max(ans, val)
		}
		m[val]++
	}
	return
}

func max(i, j int) int {
	if i > j {
		return i
	}
	return j
}
```

## [15. 三数之和](https://leetcode.cn/problems/3sum/description/)

```go
func threeSum(nums []int) [][]int {
    // 先变成有序，利用有序进行三指针
	sort.Slice(nums, func(i, j int) bool { return nums[i]-nums[j] < 0 })
	var (
		n      = len(nums)
		result = make([][]int, 0)
	)
	// 从第一个数开始枚举
	for i := 0; i < len(nums)-2; i++ {
		if i > 0 && nums[i-1] == nums[i] {
			continue
		}
		j := i + 1
		k := n - 1
		for j < k {
			sum := nums[i] + nums[j] + nums[k]
			if sum == 0 {
				result = append(result, []int{nums[i], nums[j], nums[k]})
				j++
                // 下面两步都是为了出现重复元素，进行移动
				for j < k && nums[j] == nums[j-1] {
					j++
				}
				for k > j && nums[k] == nums[k-1] {
					k--
				}
			} else if sum > 0 {
				k--
			} else if sum < 0 {
				j++
			}
		}
	}
	return result
}
```

## [16. 最接近的三数之和](https://leetcode.cn/problems/3sum-closest/description/)

> 三数之和变形

```java
class Solution {
    public int threeSumClosest(int[] nums, int target) {
        Arrays.sort(nums);
        int minDiff = 1_000_000;
        int ans = 0;
        for (int i = 0; i < nums.length - 2; i++) {
            int j = i + 1;
            int k = nums.length - 1;
            for (; j < k;) {
                int sum = nums[i] + nums[j] + nums[k];
                if (sum == target) {
                    return target;
                }
                int diff = Math.abs(sum - target);
                if (sum > target) {
                    if (diff < minDiff) {
                        minDiff = diff;
                        ans = sum;
                    }
                    k--;
                } else if (sum < target) {
                    if (diff < minDiff) {
                        minDiff = diff;
                        ans = sum;
                    }
                    j++;
                }
            }
        }
        return ans;
    }
}
```

## [18. 四数之和](https://leetcode.cn/problems/4sum/description/)

```go
func fourSum(nums []int, target int) (ans [][]int) {
	slices.Sort(nums)
	for i := 0; i < len(nums)-3; i++ {
		if i > 0 && nums[i] == nums[i-1] {
			continue
		}
		for j := i + 1; j < len(nums)-2; j++ {
			var (
				k = j + 1
				s = len(nums) - 1
			)
			if j > i + 1 && nums[j] == nums[j-1] {
				continue
			}
			for k < s {
				sum := nums[i] + nums[j] + nums[k] + nums[s]
				if sum == target {
					ans = append(ans, []int{nums[i], nums[j], nums[k], nums[s]})
					k++
                    s--
					// 去重
					for k < s && nums[k] == nums[k-1] {
						k++
					}
					for s > k && nums[s] == nums[s+1] {
						s--
					}
				} else if sum > target {
					s--
				} else if sum < target {
					k++
				}
			}
		}
	}
	return
}
```

## [11. 盛最多水的容器](https://leetcode.cn/problems/container-with-most-water/)

解题思路：双指针，短板效应，那边短移动那边，如果一样长，移动那边都可以

```go
func maxArea(height []int) (ans int) {
    var (
        left = 0
        right = len(height) - 1
    )
    for left < right {
        ans = max(ans, (right - left) * min(height[left], height[right]))
        if height[left] < height[right] {
            left++
        } else {
            right--
        }
    }
    return
}
```

## [42. 接雨水](https://leetcode.cn/problems/trapping-rain-water/)

### 方法一:前后缀分解

> 思路: min(最大前缀，最大后缀)-当前高度=当前桶可容纳的水滴数
> 为什么要取左右两边的前缀值呢
>
> 1. 如果左边比右边高 水就能留下来
> 2. 如果左边比右边低 水就留不下来

```go
func trap(height []int) (ans int) {
    var (
        n = len(height)
        pre_max = make([]int, n)
        suf_max = make([]int, n)
    )
    pre_max[0] = height[0]
    for i := 1; i < n; i++ {
        pre_max[i] = max(height[i], pre_max[i-1])
    }
    suf_max[n-1] = height[n-1]
    for i := n-2; i >= 0; i-- {
        suf_max[i] = max(height[i], suf_max[i+1])
    }
    for i := 0; i < n; i++ {
        ans += min(suf_max[i], pre_max[i]) - height[i]
    }
    return
}
```

分析下上面的时间复杂度和空间负责度

- 时间复杂度: O(n)
- 空间复杂度: O(n)
  时间上已经是最优的了，空间上还可以再进行优化

### 方法二: 相向双指针

>思路:
>
>1. 如果前缀最大值比后缀最大值小 => 容量就是前缀最大值 左指针向右移动
>2. 如果后缀最大值比前缀最大值小 => 容量就是后缀最大值 右指针向左移动

```go
func trap(height []int) (ans int) {
    var (
        n = len(height)
        left = 0
        right = n - 1
        pre_max = 0
        suf_max = 0
    )
    for left < right {
        pre_max = max(pre_max, height[left])
        suf_max = max(suf_max, height[right])
        if pre_max < suf_max {
            ans += pre_max - height[left]
            left++
        } else  {
            ans += suf_max - height[right]
            right--
        }
    }
    return
}
```

### 方法三: 单调栈



## [407. 接雨水 II](https://leetcode.cn/problems/trapping-rain-water-ii/)



## [905. 按奇偶排序数组](https://leetcode.cn/problems/sort-array-by-parity/)

```go
func sortArrayByParity(nums []int) []int {
    var (
        i,j = 0, len(nums) - 1
    )
    for i < j {
        if nums[i] % 2 == 0 {
            i++
        } else if nums[j] % 2 == 1 {
            j--
        } else {
            nums[i], nums[j] = nums[j], nums[i]
        }
    }
    return nums
}
```


## [有序三元组中的最大值 II](https://leetcode.cn/problems/maximum-value-of-an-ordered-triplet-ii)

> 思路: 相向双指针 枚举j


```go
func maximumTripletValue(nums []int) (ans int64) {
    var (
        n = len(nums)
        pre_max = make([]int, n)
        suf_max = make([]int, n)
    )
    pre_max[0] = nums[0]
    for i := 1; i < n; i++ {
        pre_max[i] = max(pre_max[i-1], nums[i])
    }
    suf_max[n-1] = nums[n-1]
    for j := n-2; j >= 0; j-- {
        suf_max[j] = max(suf_max[j+1], nums[j])
    }
    // 枚举j
    for j := 1; j < n - 1; j++ {
        ans = max(ans, int64((pre_max[j - 1] - nums[j]) * suf_max[j+1]))
    }
    return
}
```



## [922. 按奇偶排序数组 II](https://leetcode.cn/problems/sort-array-by-parity-ii/)

```go
func sortArrayByParityII(nums []int) []int {
    var (
        i, j = 0, 1
        length = len(nums)
    )
    for i < length && j < length {
        if nums[i] % 2 == 0 {
            i += 2
        } else if nums[j] % 2 == 1 {
            j += 2
        } else {
            nums[i], nums[j] = nums[j], nums[i]
        }
    }
    return nums
}
```

不使用额外空间

```go
func sortArrayByParityII(nums []int) []int {
	for i, j := 0, 1; i < len(nums); i += 2 {
		if nums[i]%2 == 1 {
			for nums[j]%2 == 1 {
				j += 2
			}
			nums[i], nums[j] = nums[j], nums[i]
		}
	}
	return nums
}
```

## [26. 删除有序数组中的重复项](https://leetcode.cn/problems/remove-duplicates-from-sorted-array/)

```java
// 法一，栈实现
public int removeDuplicates(int[] nums) {
    int stackSize = 1;
    for (int i = 1; i < nums.length; i++) {
        if (nums[stackSize - 1] != nums[i]) {
            nums[stackSize++] = nums[i];
        }
    }
    return stackSize;
}

// 法二，双指针 感觉跟栈差不多
```



## [80. 删除有序数组中的重复项 II](https://leetcode.cn/problems/remove-duplicates-from-sorted-array-ii/)

```java
// 方法一，用栈实现，非常巧妙
public int removeDuplicates(int[] nums) {
    // 入栈两个元素
    int stackSize = 2;
    for (int i = 2; i < nums.length; i++) {
        // 跟栈底每一层进行比较
        if (nums[stackSize - 2] != nums[i]) {
            nums[stackSize] = nums[i];
            stackSize++;
        }
    }
    return Math.min(stackSize, nums.length);
}
```



# 堆排序

## [220. 存在重复元素 III](https://leetcode.cn/problems/contains-duplicate-iii/description/)

```go
func containsNearbyAlmostDuplicate(nums []int, indexDiff int, valueDiff int) bool {
    if len(nums) <= 1 || indexDiff < 0 || valueDiff < 0 {
        return false
    }

    // 桶的宽度设为 t+1 的原因是为了保证同一个桶内的任意两个数都满足条件
    bucketSize := valueDiff + 1
    buckets := make(map[int]int)

    for i, num := range nums {
        // 计算当前数字属于哪个桶
        bucketNum := getBucketID(num, bucketSize)

        // 检查当前桶及相邻桶
        // 边界情况，例如 valueDiff = 3, 桶A包含数字10, 11, 12, 13桶B包含数字14, 15, 16, 17，此时两个桶的差值可能小于等于valueDiff
        if _, ok := buckets[bucketNum]; ok {
            return true
        }
        if val, ok := buckets[bucketNum-1]; ok && abs(val-num) <= valueDiff {
            return true
        }
        if val, ok := buckets[bucketNum+1]; ok && abs(val-num) <= valueDiff {
            return true
        }

        // 将当前数字放入桶中
        buckets[bucketNum] = num

        // 移除超出范围的桶
        if i >= indexDiff {
            delete(buckets, getBucketID(nums[i-indexDiff], bucketSize))
        }
    }
    return false
}

func getBucketID(num int, bucketSize int) int {
    if num >= 0 {
        return num / bucketSize
    }
    return (num+1)/bucketSize - 1
}

func abs[T int](num T) T {
	if num < 0 {
		return -num
	}
	return num
}
```

# 前缀和

## [303. 区域和检索 - 数组不可变](https://leetcode.cn/problems/range-sum-query-immutable/)

>用长度为n+1的数组s保存前缀和
>
>| arr  | 1    | 2    | 3    | 4    |      |
>| ---- | ---- | ---- | ---- | ---- | ---- |
>| s    | 0    | 1    | 3    | 6    | 10   |
>
>比如计算`arr[1, 2]`的值，就等于`s[right+1]−s[left]` = `s[3]−s[1]` = 6 -1 = 5
>
>推导过程如下：`arr[left, right] ` = ` arr[0, right] - arr[0, left -  1]`  = ` s[right + 1] - s[left]`
>
>核心是 **子数组和 = 两个前缀和的差值**

```go
type NumArray struct {
	s []int
}

func Constructor(nums []int) NumArray {
	s := make([]int, len(nums)+1)
	s[0] = 0
	for i := 0; i < len(nums); i++ {
		s[i+1] = s[i] + nums[i]
	}
	return NumArray{s: s}
}

func (this *NumArray) SumRange(left int, right int) (ans int) {
	// 公式 arr[left, right] = arr[0, right] - arr[0, left-1] = s[right+1] - s[left]
	return this.s[right+1] - this.s[left]
}
```



## [560. 和为 K 的子数组](https://leetcode.cn/problems/subarray-sum-equals-k/)

这个题不满足滑动窗口的解法，滑动窗口需要数组是单调的

这道题也是用了前缀和的性质，区别是要找任意区间数组和为k的个数，所以得有个for循环来做差

![image-20260816181250630](https://cdn.fengxianhub.top/resources-master/image-20260816181250630.png)

```go
// 前缀和做法，时间复杂度O(n^2)
func subarraySum(nums []int, k int) (ans int) {
	s := make([]int, len(nums) + 1)
    s[0] = nums[0]
    for index, _ := range nums {
        s[index+1] = s[index] + nums[index]
    }
    for i := 0; i < len(s); i++ {
        for j := i + 1; j < len(s); j++ {
            if s[j] - s[i] == k {
                ans++
            }
        }
    }
    return
}

// 哈希表做法
// 前缀和：pre[i] = nums[0] + nums[1] + ... + nums[i-1]
// 子数组 nums[i..j] 的和 = pre[j+1] - pre[i]
// 要找的是：pre[j+1] - pre[i] = k → pre[i] = pre[j+1] - k
// 所以当我们遍历到位置 j 时，只需要看之前有没有出现过 pre[j+1] - k 这个值！
func subarraySum(nums []int, k int) (ans int) {
	preSum := 0
    m := map[int]int{0: 1}
    for _, val := range nums {
        preSum += val
        if count, ok := m[preSum-k]; ok {
            ans += count
        }
        m[preSum]++
    }
    return
}
```



```java
public int subarraySum(int[] nums, int k) {
    int[] s = new int[nums.length + 1];
    s[0] = 0;
    for (int i = 0; i < nums.length; i++) {
        s[i + 1] = s[i] + nums[i];
    }
    int result = 0;
    // 公式 arr[left] ... arr[right] = arr[0] ... arr[right] - arr[0] + arr[left-1]  = s[right+1] - s[left]
    Map<Integer, Integer> map = new HashMap<>(nums.length, 1);
    for (int sj : s) {
        result += map.getOrDefault(sj - k, 0);
        map.merge(sj, 1, Integer::sum); // map[sj]++
    }
    return result;
}
```





## [437. 路径总和 III](https://leetcode.cn/problems/path-sum-iii/)

这道题跟和为K的子数组一样，只不过需要从上往下遍历树。需要注意的是

```go
func pathSum(root *TreeNode, targetSum int) (ans int) {
    if root == nil {
        return 0
    }
    m := map[int]int{0: 1}
    var dfs func(*TreeNode, int)
    dfs = func(node *TreeNode, s int) {
        if node == nil {
            return
        }
        s += node.Val
        ans += m[s-targetSum]
        m[s]++
        dfs(node.Left, s)
        dfs(node.Right, s)
        m[s]--
    }
    dfs(root, 0)
    return
}
```

## [1524. 和为奇数的子数组数目](https://leetcode.cn/problems/number-of-sub-arrays-with-odd-sum/)

这个题直接前缀和枚举时间复杂度为`O(n^2)`，会超时

```java
public int numOfSubarrays(int[] arr) {
    int[] pre = new int[arr.length + 1];
    pre[0] = 0;
    for (int i = 0; i < arr.length; i++) {
        pre[i + 1] = pre[i] + arr[i];
    }
    int ans = 0;
    // arr[i] ... arr[j] = arr[0] + arr[j] - arr[0] + ... arr[i-1] = pre[j+1] - pre[i]
    // arr[i] = pre[i+1] - pre[i]
    for (int i = 0; i < arr.length; i++) {
        for (int j = i; j < arr.length; j++) {
            int sum = pre[j + 1] - pre[i];
            if (sum % 2 != 0){
                ans++;
            }
        }
    }
    return ans % ((int) Math.pow(10.0, 9.0) + 7);
}
```

>**"子数组和"问题 → 转成"前缀和之差" → 只关心奇偶 → 用两个计数器统计"之前有多少奇/偶前缀"，一次遍历 O(n) 累加。** 这就是子数组计数类题的标准套路（类似"和为 K 的子数组"用哈希计数）
>
>**一奇一偶相减 = 奇数**
>
>设 `pre[k] = arr[0] + arr[1] + ... + arr[k-1]`（前 k 个数的和，`pre[0]=0`）。
>
>那子数组 `arr[i..j]` 的和 = `pre[j+1] - pre[i]`。
>
>（比如 `arr[2..4]` 的和 = 前 5 个的和 − 前 2 个的和 = `pre[5] - pre[2]`。）
>
>所以**"子数组和是奇数"** 就等价于 **"`pre[j+1]` 和 `pre[i]` 一奇一偶"**。
>
>## 第三步：问题变成"数配对"
>
>现在问题变成：
>
>有一串数 `pre[0], pre[1], ..., pre[n]`，问有多少对 `(i, j)`（`i < j`）是**一奇一偶**？
>
>因为每一对一奇一偶的 `(pre[i], pre[j])` 就对应一个和为奇数的子数组。
>
>## 第四步：怎么数配对？只数个数就够了！
>
>关键洞察：**要数"一奇一偶的配对"，根本不需要两两比较，只需要知道"到目前为止有几个奇数、几个偶数"。**
>
>举例。假设前缀和依次是：`0(偶), 1(奇), 3(奇), 4(偶)`。
>
>从左往右看，边走边记：
>
>| 当前 pre | 奇偶 | 之前有几个偶    | 之前有几个奇 | 新增奇数子数组 | 累计 ans |
>| :------- | :--- | :-------------- | :----------- | :------------- | :------- |
>| 0        | 偶   | —（它是第一个） | —            | 0              | 0        |
>| 1        | 奇   | 1（就是那个 0） | 0            | 配 1 个偶 → +1 | 1        |
>| 3        | 奇   | 1               | 1            | 配 1 个偶 → +1 | 2        |
>| 4        | 偶   | 1               | 2            | 配 2 个奇 → +2 | 4        |
>
>**每来一个新前缀：**
>
>- 如果它是**奇**，就和**之前所有的偶**各配成一对 → `ans += 偶的个数`；
>- 如果它是**偶**，就和**之前所有的奇**各配成一对 → `ans += 奇的个数`；
>- 然后把它自己记进"奇/偶个数"里。
>
>就这么简单。**一路扫过去，只维护两个计数器：`even` 和 `odd`**

时间复杂度`O(n)`，空间复杂度`O(n)`

```java
public int numOfSubarrays(int[] arr) {
    int[] pre = new int[arr.length + 1];
    pre[0] = 0;
    for (int i = 0; i < arr.length; i++) {
        pre[i + 1] = pre[i] + arr[i];
    }
    int ans = 0;
    int oddCnt = 0;
    int evenCnt = 0;
    final int MOD = ((int) Math.pow(10.0, 9.0) + 7);
    for (int n : pre) {
        if (n % 2 == 0) {
            ans += oddCnt;
            evenCnt++;
        } else {
            ans += evenCnt;
            oddCnt++;
        }
        // 需要注意，为了防止溢出，每次循环完都取模
        ans %= MOD;
    }
    return ans % MOD;
}
```

优化后时间复杂度为`O(1)`

为什么 `0 ^ 1 = 1` 就等于"pre[1] 是奇"？

看 `pre[1]` 是怎么来的：`pre[1] = pre[0] + arr[0]`。

- `pre[0] = 0`，是**偶** → 奇偶位记作 `0`；
- `arr[0] = 1`，是**奇** → 奇偶位记作 `1`；
- `pre[1] = pre[0] + arr[0] = 0 + 1 = 1`，是**奇**。

```java
public int numOfSubarrays(int[] arr) {
    final int MOD = 1_000_000_007;
    int evenCnt = 1;      // pre[0]=0，偶数前缀 1 个
    int oddCnt = 0;
    int pre = 0;          // 前缀和奇偶：0 偶，1 奇
    long ans = 0;

    for (int x : arr) {
        pre ^= (x & 1);   // 更新奇偶
        if (pre == 0) {
            ans += oddCnt;
            evenCnt++;
        } else {
            ans += evenCnt;
            oddCnt++;
        }
    }
    return (int) (ans % MOD);
}
```

压行版本

```java
public int numOfSubarrays(int[] arr) {
    int sum = 0;
    int[] count = {1,0};
    long ans = 0;
    for (int j : arr) {
        ans += count[(sum = (sum + j) & 1) ^ 1];
        count[sum]++;
    }
    return (int)(ans % 1_000_000_007);
}
```





# 单调队列

[239. 滑动窗口最大值](https://leetcode.cn/problems/sliding-window-maximum/)

![image-20261107225720149](https://cdn.fengxianhub.top/resources-master/image-20261107225720149.png)

```java
// 方法一，用treeMap => O(n logk)
public int[] maxSlidingWindow(int[] nums, int k) {
    int[] resultArray = new int[nums.length - k + 1];
    TreeMap<Integer, Integer> map = new TreeMap<>();
    for (int i = 0; i < k; i++) {
        map.merge(nums[i], 1, Integer::sum);
    }
    resultArray[0] = map.lastKey();
    for (int i = 1; i <= nums.length - k; i++) {
        map.merge(nums[i + k - 1], 1, Integer::sum);
        Integer count = map.get(nums[i - 1]);
        if (count != null && count <= 1) {
            map.remove(nums[i - 1]);
        } else {
            map.merge(nums[i - 1], -1, Integer::sum);
        }
        Integer max = map.lastKey();
        resultArray[i] = max;
    }

    return resultArray;
}

// 单调队列 O(n)
public int[] maxSlidingWindow(int[] nums, int k) {
    int n = nums.length;
    int[] res = new int[n - k + 1];
    Deque<Integer> dq = new ArrayDeque<>(); // 存下标
    for (int i = 0; i < n; i++) {
        // 队头过期
        if (!dq.isEmpty() && dq.peekFirst() <= i - k) {
            dq.pollFirst();
        }
        // 队尾维护单调递减
        while (!dq.isEmpty() && nums[dq.peekLast()] <= nums[i]) {
            dq.pollLast();
        }
        dq.offerLast(i);
        // 窗口形成后记录
        if (i >= k - 1) {
            res[i - k + 1] = nums[dq.peekFirst()];
        }
    }
    return res;
}
```





# 单调栈

## [402. 移掉 K 位数字](https://leetcode.cn/problems/remove-k-digits/)

单调栈解法，只要栈顶的元素比当前元素大，就一直弹出

```java
public String removeKdigits(String num, int k) {
    Stack<Character> stack = new Stack<>();
    char[] chars = num.toCharArray();
    for (int i = 0; i < chars.length; i++) {
        for (; !stack.isEmpty() && stack.peek() > chars[i] && k > 0; k--) {
            stack.pop();
        }
        stack.push(chars[i]);
    }
    while (k > 0 && !stack.isEmpty()) {
        stack.pop();
        --k;
    }
    StringBuilder sb = new StringBuilder();
    for (Character ch : stack) {
        if (sb.length() == 0 && ch == '0') {
            continue;
        }
        sb.append(ch);
    }
    String ans = sb.toString();
    return ans.isEmpty() ? "0" : ans;
}
```



```java
// 暴力解法 从左往右贪心，删除左边比右边大的数
// 时间复杂度O(k * n)
public String removeKdigits(String num, int k) {
    for (int i = 0; i < k; i++) {
        num = doRemoveKdigits(num);
    }
    if (num == null || num.isEmpty()) {
        return null;
    }
    // 如果左边是0 也要移除
    while (num.charAt(0) == '0') {
        num = num.substring(1);
    }
    return num;
}

private String doRemoveKdigits(String nums) {
    // 从左往右边贪心，如果左边比右边大，移除
    char[] chars = nums.toCharArray();
    int index = chars.length - 1;
    for (int i = 0; i < chars.length - 1; i++) {
        if (chars[i] > chars[i + 1]) {
            index = i;
            break;
        }
    }
    return nums.substring(0, index) + nums.substring(index + 1);
}
```

## [316. 去除重复字母](https://leetcode.cn/problems/remove-duplicate-letters/)

这个题跟上面的有点类似，区别是，入栈的条件变成判断当前元素小于栈顶元素，并且右侧还有该元素

```java
public String removeDuplicateLetters(String s) {
    int[] count = new int[26];      // 剩余出现次数
    boolean[] inStack = new boolean[26]; // 是否已在栈中
    for (char ch : s.toCharArray()) {
        count[ch - 'a']++;
    }

    StringBuilder stack = new StringBuilder();
    for (char ch : s.toCharArray()) {
        count[ch - 'a']--;          // 当前字符用掉一次

        if (inStack[ch - 'a']) continue; // 已在栈中，跳过

        // 栈顶字符比当前大，且栈顶后面还会出现 → 弹出
        while (stack.length() > 0) {
            char top = stack.charAt(stack.length() - 1);
            if (top > ch && count[top - 'a'] > 0) {
                stack.deleteCharAt(stack.length() - 1);
                inStack[top - 'a'] = false;
            } else {
                break;
            }
        }

        stack.append(ch);
        inStack[ch - 'a'] = true;
    }

    return stack.toString();
}
```

# 图算法

## [1202. 交换字符串中的元素](https://leetcode.cn/problems/smallest-string-with-swaps/)

还没做 TODO

# 排序

## [912. 排序数组](https://leetcode.cn/problems/sort-an-array/)

这道题单纯快排还不行，在重复数组的case过不了，还需要优化下

## 快排

快排 = **选一个基准，把比它小的扔左边、大的扔右边，然后左右两边各自递归**。

```java
void quickSort(int[] a, int l, int r) {
    if (l >= r) return;                    // 0 或 1 个元素，不用排
    int pivot = a[l], i = l, j = r;
    while (i < j) {
        while (i < j && a[j] >= pivot) j--; // 右往左找小的
        a[i] = a[j];                       // 填左坑
        while (i < j && a[i] <= pivot) i++; // 左往右找大的
        a[j] = a[i];                       // 填右坑
    }
    a[i] = pivot;                          // pivot 归位
    quickSort(a, l, i - 1);
    quickSort(a, i + 1, r);
}
```



# other

## [3105. 最长的严格递增或递减子数组](https://leetcode.cn/problems/longest-strictly-increasing-or-strictly-decreasing-subarray/)

```java
public int longestMonotonicSubarray(int[] nums) {
    if (nums.length == 1) {
        return 1;
    }
    int left = 0;
    int max = 1;
    int cnt = nums[1] - nums[0];
    Boolean isUp = cnt == 0 ? null : cnt > 1;
    for (int right = 1; right < nums.length; right++) {
        int offset = nums[right] - nums[right - 1];
        if (offset == 0) {
            left = right;
            isUp = null;
        } else {
            if ((offset > 0 && Boolean.FALSE.equals(isUp)) || (offset < 0 && Boolean.TRUE.equals(isUp))) {
                left = right - 1;
            }
            isUp = offset > 0;
        }
        max = Math.max(max, right - left + 1);
    }
    return max;
}
```





## [3364. 最小正和子数组](https://leetcode.cn/problems/minimum-positive-sum-subarray/)

方法有很多种

| #    | 解法                                      | 时间复杂度      | 空间复杂度 | 正确性       | 代码量 | 评价                                                         |
| :--- | :---------------------------------------- | :-------------- | :--------- | :----------- | :----- | :----------------------------------------------------------- |
| 1    | **暴力枚举左右端点 + 每次求和**           | O(n²·r) ≈ O(n³) | O(1)       | ✅            | 短     | 最原始，纯教学用，必超时                                     |
| 2    | **枚举长度 + 滑窗**（你第一版）           | O(n·k)          | O(1)       | ✅            | 中     | 思路对，但变量名乱、分支冗余、初始窗口重复算                 |
| 3    | **前缀和 + 枚举左右端点**（你现在这版）   | O(n·k)          | O(n)       | ✅            | 中     | 逻辑终于对了，但**复杂度和滑窗同阶**，常数还更大（两次查表），"优化了个寂寞" |
| 4    | **前缀和 + TreeMap（`lowerKey` 找前驱）** | **O(n log n)**  | O(n)       | ✅            | 短     | ⭐ **性价比之王**，`lowerKey` 一行就是题眼，语义天然契合"最小正和" |
| 5    | **前缀和 + 单调队列**                     | **O(n)**        | O(n)       | ⚠️ 需额外处理 | 中     | 理论最快，但队列存的是窗口最大 `pre`，若 `≥ pre[j]` 不合法，**没法退而求其次找次大值**，要额外维护，实现别扭，**不推荐** |



前缀和解法

```java
// 3, -2, 1, 4
// 0 3 1 2 4
// num[i] + num[...j] = num[j] - num[i-1] = pre[j+1] - pre[i]
// num[i] = num[i + 1] - num[i]
public int minimumSumSubarray(List<Integer> nums, int l, int r) {
    int[] preSum = new int[nums.size() + 1];
    int[] arr = nums.stream().mapToInt(Integer::intValue).toArray();
    preSum[0] = 0;
    int ans = Integer.MAX_VALUE;
    for (int i = 1; i <= nums.size(); i++) {
        preSum[i] = preSum[i - 1] + arr[i - 1];
    }
    // 0 - 2, 1 - 3, 2 - 4
    // 0 - 3, 1 - 4
    // pre[2+1] - pre[0], pre[3+1] - pre[1], pre[4+1] - pre[2]
    // pre[3+1] - pre[0], pre[4+1] - pre[1]
    for (int left = 0; left < nums.size(); left++) {
        // 右端点需要满足两条约束条件
        // 1. l ≤ right - left + 1 ≤ r => l + left - 1 <= right <= r + left - 1
        // 2. 数组越界 right <= n - 1
        // 取交集  l + left - 1 <= right <= Math.min(n - 1, r + left - 1)
        // right >= l + left - 1 是恒成立的，可以去掉
        for (int right = left + l - 1; right >= l + left - 1 && right <= Math.min(nums.size() - 1, r + left - 1); right++) {
            int sum = preSum[right + 1] - preSum[left];
            if (sum > 0) {
                ans = Math.min(ans, sum);
            }
        }
    }
    return ans == Integer.MAX_VALUE ? -1 : ans;
}
```

暴力枚举

```java
public int minimumSumSubarray(List<Integer> nums, int l, int r) {
    int ans = Integer.MAX_VALUE;
    int[] arr = nums.stream().mapToInt(Integer::intValue).toArray();
    for (int len = l; len <= r && len <= arr.length; len++) {
        int windowSum = 0;
        for (int j = 0; j < len; j++) {
            windowSum += arr[j];
        }
        if (windowSum > 0) {
            ans = Math.min(ans, windowSum);
        }
        for (int j = len; j < nums.size(); j++) {
            windowSum = windowSum + arr[j] -arr[j - len];
            if (windowSum > 0) {
                ans = Math.min(ans, windowSum);
            }
        }
    }
    return ans != Integer.MAX_VALUE ? ans : -1;
}
```





## [189. 轮转数组](https://leetcode.cn/problems/rotate-array/)

```java
public void rotate(int[] nums, int k) {
    k %= nums.length;
    reverse(nums, 0, nums.length - 1);
    reverse(nums, 0, k - 1);
    reverse(nums, k, nums.length - 1);
}

private void reverse(int[] nums, int left, int right) {
    while (left < right) {
        nums[left] ^= nums[right];
        nums[right] ^= nums[left];
        nums[left] ^= nums[right];
        left++;
        right--;
    }
}
```

## [56. 合并区间](https://leetcode.cn/problems/merge-intervals/)

```java
public int[][] merge(int[][] intervals) {
    Arrays.sort(intervals, (a1, a2) -> a1[0] - a2[0]);
    int[][] ans = new int[intervals.length + 1][2];
    int[] current = intervals[0];
    int count = 0;
    for (int i = 1; i < intervals.length; i++) {
        // 可以和下一个区间合并
        if (intervals[i][0] <= current[1]) {
            current = new int[]{current[0], Math.max(current[1], intervals[i][1])};
        } else {
            // 合并不了了 记录答案
            ans[count++] = new int[]{current[0], current[1]};
            current = intervals[i];
        }
    }
    ans[count] = current;
    int[][] result = new int[count + 1][2];
    count = 0;
    for (int[] an : ans) {
        if (an[0] != 0 || an[1] != 0) {
            result[count++] = an;
        }
    }
    return result;
}
```

## [394. 字符串解码](https://leetcode.cn/problems/decode-string/)

面试手撕题

```java
public String decodeString(String s) {
    Stack<Integer> countStack = new Stack<>();
    Stack<StringBuilder> strStack = new Stack<>();
    StringBuilder cur = new StringBuilder();
    int num = 0;

    for (char ch : s.toCharArray()) {
        if (Character.isDigit(ch)) {
            num = num * 10 + (ch - '0');          // 多位数
        } else if (ch == '[') {
            countStack.push(num);
            strStack.push(cur);
            num = 0;
            cur = new StringBuilder();             // 重置，处理括号内
        } else if (ch == ']') {
            int count = countStack.pop();
            StringBuilder prev = strStack.pop();
            prev.append(cur.toString().repeat(count));
            cur = prev;                            // 拼回外层
        } else {
            cur.append(ch);                        // 普通字母
        }
    }
    return cur.toString();
}
```



## [53. 最大子数组和](https://leetcode.cn/problems/maximum-subarray/)

这题可以转换为前缀和和买卖最佳股票时机问题

请注意，由于题目要求子数组不能为空，应当**先计算前缀和-最小前缀和，再更新最小前缀和**。相当于不能在同一天买入股票又卖出股票。

 ```java
 // 前缀和解法
 // arr[0] + arr[1] + ... + arr[n] = pre[n+1]
 // arr[left, right] = arr[0, right] - arr[0, left-1] = pre[right+1] - pre[left]
 public int maxSubArray(int[] nums) {
     int preSum = 0;
     int ans = Integer.MIN_VALUE;
     int minPre = 0;
     for (int num : nums) {
         preSum += num;
         ans = Math.max(ans, preSum - minPre);
         // 维护最小前缀和
         minPre = Math.min(minPre, preSum);
     }
     return ans;
 }
 
 // 动态规划做法
 public int maxSubArray(int[] nums) {
     int[] dp = new int[nums.length+1];
     dp[0] = nums[0];
     int ans = dp[0];
     for (int i = 1; i < nums.length; i++) {
         dp[i] = Math.max(dp[i - 1], 0) + nums[i];
         ans = Math.max(ans, dp[i]);
     }
     return ans;
 }
 ```



# 周赛题

## [4121. 使数组中所有元素相等的最小成本](https://leetcode.cn/problems/minimum-cost-to-make-all-array-elements-equal/)

```java
```









































