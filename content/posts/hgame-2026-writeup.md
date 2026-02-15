+++
title = "HGAME 2026 Writeup"
draft = true
kicker = ""
hero = "ox-hugo/_20260213-093151screenshot.png"
+++

> It's V _period_, damn it!


## Test NC {#test-nc}


### 题目描述 {#题目描述}

Just test your NetCat.

尝试连接远程环境，并通过远程环境的shell获取flag。

> PWN方向题目约定俗成的内容
>
> 1.  PWN方向的题目一般会通过一个TCP连接进行交互，被攻击的可执行程序的stdio会被重定向到这个TCP连接上。
> 2.  常见的交互工具主要有两个，一个是NetCat，一般用于手动交互；另一个是pwntools，一般用于实现攻击脚本。
> 3.  用户态PWN方向的题目的flag一般存在远程环境的/flag文件或与可执行文件相同目录下的flag文件中。
> 4.  在PWN题目中，你需要利用赛题服务的漏洞实现远程代码执行（RCE），以此读取flag文件的内容。


### 解题思路 {#解题思路}

没什么好说的，直接下载 `netcat` 即可。
什么你说 Windows 怎么用 `netcat` ？ 用 [scoop](https://scoop.sh)。

{{< figure src="/ox-hugo/WindowsTerminal_7gAVDCfFyq.png" >}}


### Flag {#flag}

`hgame{Y0UR_c4n-coNNect-T0-The-r3mote_eNViR0nMEnt_T0_GEt_fl@g0}`


## Classic {#classic}


### 题目描述 {#题目描述}

聪明的你肯定一下子就看出来了


### 解题思路 {#解题思路}

该题更简单的做法是，注意到文本里面有 `Hmnknèdi` 的字符 `è` ，
大概可以猜到这个单词表示维吉尼亚（Vigenère）。
因此，用该已知明文对着密文薅，就能碰出密文的 Key： `AMEHG` 。
这直接跳过了更难的 RSA 攻击。
{{< sidenote >}} 遇到这种古典密码的题目，请相信 [dcode.fr](https://dcode.fr) 。 {{< /sidenote >}}

```text
Aba Agnyjxxi xkinim yty rjv btzzpmkh wa Ookzpxlq; aw vue xlqmf hunjakhc cz 1553 tb sbq Awzfusq Fcandm Vmlwhmfs Edfxsvn, sql ls qmk qzgqv denqj Yhaqfare due to his 1586 improvements, leaving Bellaso wrongly credited for three centuries.  <br>It used a key to cycle through 26 Caesar alphabets like a deck of cards, earning it the title of "the unbreakable cipher."  <br>In the 19th century, Babbage exposed its periodic weakness, delivering a fatal blow that ended its two-century-long myth.  <br>anyway,I hope you would like classical cryptography。This is your flag:VIDAR{The Collision of the New and the Old}
```

如果你愿意看看这 RSA 是怎么破解的，原题加密代码在下方：
他的高位 Leak 暗示了这道题是 **Coppersmith 攻击** 。
该题 `n` 的位数约为 1024 位，而 `p` 还需还原 230 位，
因为 \\(230 \leq \frac{1}{4}\times 1024\\) ，可以在多项式时间内还原出 `p` 。

```python
from Crypto.Util.number import *
from secret import flag
p = getPrime(512)
q = getPrime(512)
n = p * q
e = 65537
leak = p >> 230
m = bytes_to_long(flag)
c = pow(m,e,n)
print("n=",n)
print("leak=",leak)
print("c=",c)
'''
n= 103581608824736882681702548494306557458428217716535853516637603198588994047254920265300207713666564839896694140347335581147943392868972670366375164657970346843271269181099927135708348654216625303445930822821038674590817017773788412711991032701431127674068750986033616138121464799190131518444610260228947206957
leak= 6614588561261434084424582030267010885893931492438594708489233399180372535747474192128
c= 38164947954316044802514640871285562707869793354907165622336840432488893861610651450862702262363481097538127040490478908756416851240578677195459996252755566510786486707340107057971217557295217072867673485369358370289506549932119879791474279677563080377456592139035501163534305008864900509896586230830001710243
'''
```

```python
# 将此代码复制到 SageMath 中运行 (例如 SageMathCell)
from Crypto.Util.number import long_to_bytes

# 1. 填入数据
n = 103581608824736882681702548494306557458428217716535853516637603198588994047254920265300207713666564839896694140347335581147943392868972670366375164657970346843271269181099927135708348654216625303445930822821038674590817017773788412711991032701431127674068750986033616138121464799190131518444610260228947206957
leak = 6614588561261434084424582030267010885893931492438594708489233399180372535747474192128
c = 38164947954316044802514640871285562707869793354907165622336840432488893861610651450862702262363481097538127040490478908756416851240578677195459996252755566510786486707340107057971217557295217072867673485369358370289506549932119879791474279677563080377456592139035501163534305008864900509896586230830001710243
e = 65537

# 2. 构造多项式
# 模数为 n
P.<x> = PolynomialRing(Zmod(n))

# 恢复 p 的高位。因为是右移230位泄露的，所以左移回去就是高位。
p_high = leak << 230

# 我们寻找 p 的形式： p = p_high + x
f = p_high + x

# 3. 运行 Coppersmith 攻击 (关键调整在这里)
# beta: 也就是 p 的大小相对于 n 的比例。p 是 n 的因子，p approx n^0.5，所以 beta=0.5
# epsilon: 控制格的大小。越小越精确，但越慢。默认通常不够，这里设为 0.04
print("Running optimized Coppersmith attack...")

# 注意：我们是在模 n 下寻找 f(x) 的小根，使得 f(x) 与 n 有公因子 (即 p)
roots = f.small_roots(X=2^230, beta=0.5, epsilon=0.04)

if roots:
    print("Root found:", roots[0])
    p_recovered = p_high + Integer(roots[0])

    # 验证
    if n % p_recovered == 0:
        print("Success! p recovered.")
        q = n // p_recovered
        phi = (p_recovered - 1) * (q - 1)
        d = inverse_mod(e, phi)
        m = pow(c, d, n)

        try:
            flag_key = long_to_bytes(m)
            print("Recovered Key (RSA Plaintext):", flag_key)
        except:
            print("Decryption failed to convert to bytes")
    else:
        print("Recovered p is incorrect.")
else:
    print("Still no roots found. Try decreasing epsilon further (e.g., 0.03).")
```

运行结果如下：
{{< sidenote >}} 虽然这的确和我们用 dcode.fr 碰出来的 key `AMEHG` 很像，但是不知道为什么还是有点差距。 {{< /sidenote >}}
![](/ox-hugo/_20260213-142339screenshot.png)


### Flag {#flag}

`VIDAR{The Collision of the New and the Old}`


## ezRSA {#ezrsa}


### 题目描述 {#题目描述}

简单签个到

<a id="code-snippet--server.py"></a>
```python
import socketserver
import logging
import random
import os
import io
from Crypto.Util.Padding import pad
from Crypto.Util.number import *
import base64

flag = pad(os.environ.get("FLAG", "flag{fake_flag}").encode(), 127)

HOST = '0.0.0.0'
PORT = 10000

menu="""1. Encrypt message
2. Decrypt message
3. Get flag
Your choice > """

class ezRSA(socketserver.StreamRequestHandler):
    def handle(self):
        global istream, ostream

        logging.info(f"connection from {self.client_address}")
        istream = io.TextIOWrapper(self.rfile, encoding="UTF-8")
        ostream = io.TextIOWrapper(self.wfile, encoding="UTF-8", write_through=True)

        p = getPrime(512)
        q = getPrime(512)
        phi = (p - 1) * (q - 1)
        e = random.getrandbits(50)
        while GCD(e, phi) != 1:
            e = random.getrandbits(50)

        d = pow(e, -1, phi)

        n = p * q

        safe = True

        while True:
            print(menu, end='', file=ostream)
            try:
                choice = int(istream.readline().strip())
                if choice == 1:
                    print('plz give me your plaintext:', file=ostream)
                    plain = int(istream.readline().strip())

                    print('and the bit you want to flip:', file=ostream)
                    x = int(istream.readline().strip())

                    cipher = pow(plain, e ^ (1 << x), n)
                    cipher = long_to_bytes(cipher)

                    if not safe:
                        cipher = self.disguise(cipher)
                    print(base64.b64encode(cipher).decode(), file=ostream)
                elif choice == 2:
                    print('plz give me your ciphertext:', file=ostream)
                    cipher = int(istream.readline().strip())

                    plain = pow(cipher, d, n)
                    plain = long_to_bytes(plain)

                    if not safe:
                        plain = self.disguise(plain)
                    print(base64.b64encode(plain).decode(), file=ostream)
                elif choice == 3:
                    secret = pow(bytes_to_long(flag), e, n)

                    safe = False

                    print(base64.b64encode(long_to_bytes(secret)).decode(), file=ostream)

            except ValueError as e:
                print("Invalid format.", file=ostream)
                continue

    def disguise(self, msg):
        res = bytearray(msg)
        mask = os.urandom(1)
        for i in range(len(res)):
            res[i] = res[i] ^ int.from_bytes(mask)
        for i in range(len(msg) - 1, -1, -1):
            res[i] = res[i] ^ int.from_bytes(mask)
            mask = os.urandom(1)
        return bytes(res)


if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    with socketserver.TCPServer((HOST, PORT), ezRSA) as server:
        logging.info(f"listening on {HOST}:{PORT}")
        server.serve_forever()
```


### 解题思路 {#解题思路}

可行攻击链：先在 safe=True 阶段恢复 n,e，
拿到 flag 密文后利用 disguise 只泄露最后 1 字节的缺陷，
构造“256 进制分数位”恢复明文。

请求 Get flag 拿到真实密文后，利用 disguise 的缺陷“最后 1 字节不被掩盖”，
把解密 oracle 变成“泄露明文末字节”的 oracle。

用乘法同态查询 Dec(c_flag \* (256^k)^e mod n)，
逐轮恢复 q_k=floor(256^k\*m/n) 的 256 进制数字，并收缩区间直到唯一明文，
最后按 127 字节 PKCS#7 去 padding 提取 flag。


### Flag {#flag}

`hgame{32Rs@-1s-ST1lI_pretty_e2,r1gHt?47654e}`


## ezDLP {#ezdlp}


### 题目描述 {#题目描述}

我觉得还是太简单了

<a id="code-snippet--ezDLP-server.py"></a>
```python { linenos=true, anchorlinenos=true, lineanchors=org-coderef--f1b82e }
from Crypto.Util.number import long_to_bytes, getPrime
from Crypto.Cipher import AES
from Crypto.Util.Padding import pad, unpad
from base64 import b64encode
import hashlib
from sage.all import *
from secret import getRandomMatrix

with open('flag.txt', 'rb') as f:
    flag = pad(f.read(), AES.block_size)

# Want to factor n? I've already done it! Get it yourself.
a = Matrix(Zmod(n), getRandomMatrix()) #
n = xxx

k = getPrime(1000)
b = a ** k #                                                            (power_of_matrix)

data = [n, a, b]
save(data, "data.sobj")

key = hashlib.md5(long_to_bytes(k)).digest()

cipher = AES.new(key, AES.MODE_ECB)
ciphertext = cipher.encrypt(flag)

print(b64encode(ciphertext).decode())
# ieJNk5335o9lCy6Ar2XymrDy+HVHcQhikluNSra0kBafw1WDCyyuNPkLACeBsavy
```


### 解题思路 {#解题思路}

DLP 即 Discrete Logarithm Problem 离散对数问题。
特别的，该题是在矩阵上进行了离散对数问题。
代码[power_of_matrix](#org-coderef--f1b82e-17)即是， \\(B\equiv A^{k}\mod{n}\\) 。

其一，这 n 是一个合数，由题所述，出题人已经在 FactorDB 上把它分解了。
这是两个约537比特的素数。从而可以用中国剩余定理求解。
这是两个在有限域 \\(\mathbb{F}\_{p}\\) 和 \\(\mathbb{F}\_{q}\\) 上的计算。

\\[
B \equiv A^{k}\mod p\\\\
B \equiv A^{k}\mod q
\\]
其二是把矩阵方程转变为标量方程，即通过将 A 对角化，
剩下要做的只是求特征值的离散对数 \\(\\)


### Flag {#flag}


## Decision {#decision}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## eezzDLP {#eezzdlp}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## ezCurve {#ezcurve}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## Flux {#flux}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## babyRSA {#babyrsa}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## 打好基础 {#打好基础}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## shiori不想找女友 {#shiori不想找女友}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## Inverst on Matrix {#inverst-on-matrix}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## [REDACTED] {#redacted}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## Vidar Token {#vidar-token}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## Heap1sEz {#heap1sez}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## steins;gate {#steins-gate}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## Producer and Consumer {#producer-and-consumer}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## adrift {#adrift}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## Diary keeper {#diary-keeper}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## IONOSTREAM {#ionostream}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## gosick {#gosick}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## PVZ {#pvz}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## 看不懂的华容道 {#看不懂的华容道}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## Signal Storm {#signal-storm}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## Androuge {#androuge}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## VidarChall {#vidarchall}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## 衔尾蛇 {#衔尾蛇}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## NonceSense {#noncesense}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## Marionette {#marionette}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## 魔理沙的魔法目录 {#魔理沙的魔法目录}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## Vidarshop {#vidarshop}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## 博丽神社的绘马挂 {#博丽神社的绘马挂}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## MyMonitor {#mymonitor}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## easyuu {#easyuu}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## baby-web? {#baby-web}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## ezCC {#ezcc}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## My Little Assistant {#my-little-assistant}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}


## 《文文。新闻》 {#文文-新闻}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}


### Flag {#flag}
