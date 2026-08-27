# HashTable 
Hashtable<K,V>
public synchronized V put(...)
-> perfomance thấp do khóa toàn bộ

# ConcurrentHashMap: chỉ khóa cái đang làm, ko khóa toàn bộ 

# CAS: COMPARE AND SWAP: Ý tưởng:

"Chỉ cập nhật nếu giá trị vẫn giống lúc tôi đọc"

Ví dụ:

Ban đầu:

count = 0

Thread A:

tôi thấy count = 0

Thread B đổi:

count = 1

Thread A muốn:

update 0 -> 1

CAS kiểm tra:

Ủa hiện tại không còn 0 nữa


=> thất bại

Nó retry.


# Dùng các hàm atomic của ConcurrentHashMap 
1. computIfAbsent 
Ví dụ:

map.computeIfAbsent(
    "user",
    k -> new ArrayList<>()
);

Ý nghĩa:

"Nếu key chưa có thì tạo value"

Toàn bộ operation là atomic.

2. Merge 
Dùng:

map.merge(
    "apple",
    1,
    Integer::sum
);

Nó tương đương:

if(key chưa có)
    put(key,1)
else
    tăng value

nhưng atomic.

3. compute 
map.compute(
    "count",
    (k,v) -> v == null ? 1 : v+1
);

Nếu:

count chưa có

thì:

1

Nếu:

count = 5

thì:

6