+++
title = "HGAME 2026 Writeup"
draft = true
kicker = "It's V /period/, damn it!"
hero = "ox-hugo/_20260213-093151screenshot.png"
+++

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

> TLDR: RSA Coppersmith 攻击 + 古典 Vigenère 密码

该题更简单的做法是，注意到文本里面有 `Hmnknèdi` 的字符 `è` ，
大概可以猜到这个单词表示维吉尼亚（Vigenère）。
因此，用该已知明文对着密文薅，就能碰出密文的 Key： `AMEHG` 。
这直接跳过了更难的 RSA 攻击。
{{< sidenote >}} 遇到这种古典密码的题目，请相信 [dcode.fr](https://dcode.fr) 。 {{< /sidenote >}}

<a id="org-example-block--Classic-flag.txt"></a>
```text
Aba Agnyjxxi xkinim yty rjv btzzpmkh wa Ookzpxlq; aw vue xlqmf hunjakhc cz 1553 tb sbq Awzfusq Fcandm Vmlwhmfs Edfxsvn, sql ls qmk qzgqv denqj Yhaqfare due to his 1586 improvements, leaving Bellaso wrongly credited for three centuries.  <br>It used a key to cycle through 26 Caesar alphabets like a deck of cards, earning it the title of "the unbreakable cipher."  <br>In the 19th century, Babbage exposed its periodic weakness, delivering a fatal blow that ended its two-century-long myth.  <br>anyway,I hope you would like classical cryptography。This is your flag:VIDAR{The Collision of the New and the Old}
```

如果你愿意看看这 RSA 是怎么破解的，原题加密代码在下方：
他的高位 Leak 暗示了这道题是 **Coppersmith 攻击** 。
该题 `n` 的位数约为 1024 位，而 `p` 还需还原 230 位，
因为 \\(230 \leq \frac{1}{4}\times 1024\\) ，可以在多项式时间内还原出 `p` 。

<a id="code-snippet--main.py"></a>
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
```python { linenos=true, anchorlinenos=true, lineanchors=org-coderef--243d49 }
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
        while GCD(e, phi) != 1: #                                                                                  (e_is_an_odd)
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
            res[i] = res[i] ^ int.from_bytes(mask) #                                                               (xor_before_new_mask)
            mask = os.urandom(1)
        return bytes(res)


if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    with socketserver.TCPServer((HOST, PORT), ezRSA) as server:
        logging.info(f"listening on {HOST}:{PORT}")
        server.serve_forever()
```


### 解题思路 {#解题思路}

> TLDR：LSB Oracle （最低有效位预言机）

填充 flag 为 127 B。 \\(flag\in\\{0,1\\}^{127\times 8}\\)

1.  与服务器的每次连接，生成新的 \\((n,e,d)\\) 三元组。
    \\(n\in\\{0,1\\}^{1024}, e\in\\{0,1\\}^{50}\\) 。
2.  加密： \\(Enc: plain \times x \rightarrow C\\)

    输入明文 `plain` 和位移量 `x` ，
    输出密文 \\(C=plain^{e\oplus 2^{x}}\mod n\\) 。
    {{< sidenote >}} 此是位翻转预言机(Bit-flipping Oracle)，可以控制加密时用的指数的第 x 位翻转。这种攻击模型为 **故障注入** 。 {{< /sidenote >}}
3.  解密：\\(Dec:cipher \rightarrow M\\)

    输入密文 `cipher` ，
    输出明文 \\(M=cipher^{d}\mod n\\) 。
    {{< sidenote >}} 此是解密预言机，在当前连接下解密任意密文。攻击模型为 **CCA 选择密文攻击** {{< /sidenote >}}
4.  获得Flag：输出密文 \\(Secret=Flag^{e}\mod n\\) 。
    然后，设置 `safe=False` ，这之后的加密与解密输出需经过 `disguise` 函数。
5.  disguise：使用 `os.urandom(1)` 生成随机掩码并双向异或。
    意思是上了一次性密码本，理论上无法还原，两个预言机就要失效。

    {{< sidenote >}} 在RSA中，硬核位在于最低位LSB；这里直接透出了8位最低位，方便爆破。 {{< /sidenote >}}
    然后，注意到[此处](#org-coderef--243d49-85)做了 **谜之正向+反向循环** ，而且是先XOR再换新的mask。结果使得最后一字节被相同的随机数XOR了两次，
    相当于可以从解密机返回最低一字节明文。
    {{< sidenote >}} **加密不完全，就是完全不加密；** 即使 `safe=False` ，仍然可以继续利用预言机。 {{< /sidenote >}}
    最后的考点就是 LSB 预言机。

只需使用本题给出的加解密预言，就能破解出本次连接的 \\((n,e)\\) ，最后利用 LSB 机得到Flag。

1.  求解 \\(n\\) ：
    此题可以取巧地输入负数来解出 \\(n\\) 。
    一般地，我们有 GCD 同态攻击方法[^fn:1]，防止因为不能输入负数而失败。
    {{< sidenote >}} 一说很多CTF脚本库用这种更通用的方法，面对 \\(1<m<n\\) 通用。又或者，后端用了个C++库求解RSA，不支持负数底数模幂就会爆掉。 {{< /sidenote >}}

    令 \\(plain := -1\\) ，则 \\(C=(-1)^{e\oplus 2^{x}} \mod n\\) 。
    {{< sidenote >}} 我能确保 \\(e\\) 是奇数，因为在[这里](#org-coderef--243d49-32)，\\(e\\) 和 \\(\phi\\) 互质，而 \\(\phi\\) 肯定是偶数 {{< /sidenote >}}

    令 \\(x \neq 0\\) ，则必有其指数 \\(e\oplus 2^x = 1 \mod 2\\) ，
    {{< sidenote >}} 也就是说，-1的指数是个奇数，乘出来也会是-1。由模运算的性质就知道 \\(n -1\\) 是多少。 {{< /sidenote >}}

    故 \\((-1)^{e\oplus 2^{x}}=-1\\) ，\\(\color{red}C=-1 \equiv n-1 \mod n\\) 。
    输出 \\(C\\) 之后，\\(C+1\\) 就是我们的 \\(n\\) 。

2.  求解 \\(e\\) ：

    更容易理解的解法是，利用解密机产生明密文对\\((s,m)\\) ，\\(s=m^{d} \mod n\\) 。
    则 \\(s^{e}=m \mod n\\) 。

    然后，使用位翻转机，\\[e\oplus 2^{x} = \begin{cases} e+2^{x} & \text{if } e[x] = 0 \\\\\\ e-2^{x}   & \text{if } e[x]=1 \end{cases} \\]
    在本地同时计算 \\(s^{e+2^{x}}\\) 与 \\(s^{e-2^{x}}\\) ，然后提交 \\(Enc(s,x)=s^{e\oplus 2^{x}}\\) ，
    比较后者与哪一个计算结果相同，推出 \\(e[x]\\) 的值。

    另[^fn:2]：此处不需要解密机，只用位翻转机，知道 \\(e\\) 是奇数也能解出 \\(e\\) 。

3.  还原Flag：

    这里我更愿从只泄露1位数据（硬核位）讲起，可以容易地推广到泄露8位的情况。
    你现在已经计算出了 \\((n,e)\\) ，需要破解密文 \\(C=M^{e}\mod n\\)，
    同时有 LSB 机告诉你 \\(M\\) 的最低一位：\\(\text{leak}=M \mod 2\\) 。

    1.  由 RSA 的乘法同态性，\\(2^{e}C\\) 就是 \\(2M\\) 的密文，可让解密机给出 \\(2M\\) 的最后一位明文。
        由余数除法，\\[2M=q\cdot n+r\\]
        又由于 \\(2M<2n\\)，则 \\(q\in\\{0,1\\}\\) 。;
        引入模2后，\\(2M\\)显然是偶数，且 \\(n\\) 是两质数乘积，是奇数；故 \\(q\\) 与 \\(r\\) 同奇偶。
        {{< sidenote >}} 这一步实际上计算的是 \\[2M=q\cdot n+r \mod 2\\]同余方程。推广到泄露8位的情况，可以计算：\\[256M = q\cdot n + r \mod 256\\] 有唯一解 \\[q=n^{-1}r \mod 256\\]由泄露的8位唯一确定商值\\(q\\)。 {{< /sidenote >}}
        你又能从 LSB 机里看到 \\(r\\) 的最后一位推断 \\(r\\) 的奇偶性，于是推出 \\(q\\) 的实际值。

    2.  同 1) ，留下的 \\(r\equiv 2M \mod n\\) ，可继续计算 \\(2r = q\_{1}\cdot n + r\_{1}\\) 。
        这一步推断出 \\(q\_{1}\in\\{0,1\\}\\) 的具体值。
        更重要的是，你注意到（不一定是整数）方程
        \\[2M=q\cdot n + q\_{1}\cdot\frac{n}{2} + \frac{r\_{1}}{2}\\]
        同时，方程可以就余数\\(r\_{1}\\)继续递推下去：
        \\[M=(\sum\_{i=0}^{k}q\_{i}\cdot\frac{n}{2^{i}})+\frac{r\_{k}}{2^{k}}\\]
        右侧总是整数，计算出所有的 \\(q\_{i}\\) 直到收敛为一整数。

    <!--listend-->

    ```sage

    # -*- coding: utf-8 -*-

    import base64, socket, re, math, random
    from sage.all import gcd, ZZ

    HOST = "1.116.118.188"
    PORT = 30189

    def recv_until(s, token: bytes) -> bytes:
        buf = b""
        while token not in buf:
            chunk = s.recv(4096)
            if not chunk:
                break
            buf += chunk
        return buf

    def send_line(s, line: str):
        s.sendall((line + "\n").encode())

    def b64_to_int(b64s: str) -> int:
        raw = base64.b64decode(b64s.strip())
        return int.from_bytes(raw, "big")

    def enc(s, m: int, x: int) -> int:
        recv_until(s, b"Your choice >")
        send_line(s, "1")
        recv_until(s, b"plaintext")
        send_line(s, str(m))
        recv_until(s, b"flip")
        send_line(s, str(x))
        out = recv_until(s, b"\n").decode().strip()
        return b64_to_int(out)

    def get_flag_cipher(s) -> int:
        recv_until(s, b"Your choice >")
        send_line(s, "3")
        out = recv_until(s, b"\n").decode().strip()
        return b64_to_int(out)

    def recover_n(s, x_fixed=0, trials=12):
        """
        利用 Enc(m^2) == Enc(m)^2 (mod n)：
            n | Enc(m)^2 - Enc(m^2)
        多取几组 gcd 得到 n（或 n 的倍数）。
        """
        g = ZZ(0)
        for i in range(trials):
            # 选一个随机 m，尽量避免太小/太特殊
            m = ZZ.random_element(2**300, 2**320)
            c1 = ZZ(enc(s, int(m), x_fixed))
            c2 = ZZ(enc(s, int(m*m), x_fixed))

            delta = c1*c1 - c2
            g = gcd(g, abs(delta)) if g != 0 else abs(delta)

            # 顺便去掉明显的小因子（有时 gcd 出来会带 2、3 之类）
            for p in [2,3,5,7,11,13,17,19,23,29,31,37]:
                while g % p == 0:
                    g //= p

            print(f"[{i+1}/{trials}] gcd bits={g.nbits()}")

        return int(g)

    def main():
        with socket.create_connection((HOST, PORT)) as s:
            # 1) 先恢复 n（必须在点 3 前）
            n = recover_n(s, x_fixed=0, trials=14)
            print("[+] recovered n bits =", n.bit_length())
            print("[+] n =", n)

            # 2) 再拿 flag 密文（点了 3 后 safe=False，输出会被 disguise）
            Cf = get_flag_cipher(s)
            print("[+] flag ciphertext Cf =", Cf)

            # 3) 接下来需要“解密能力”（要么分解 n、要么找到 e/d 泄露/绕过 disguise）
            print("[!] Next: need factor(n) or recover d/e from remote behavior to decrypt Cf.")

    if __name__ == "__main__":
        main()
    ```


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
B \equiv A^{k}\mod p \\\\
B \equiv A^{k}\mod q
\\]
其二是把矩阵方程转变为标量方程，即通过将 A 对角化，
剩下要做的只是求特征值的离散对数 \\(\lambda\_{B}=\lambda\_{A}^{k} \mod p\\)

最后引入 Pohlig-Hellman 算法求出 K 值.
对其中含 503-bit 大素因子的分支，
只投影到光滑子群求 \\(k \mod M\\)，不直接解超大阶 DLP。

意即，若 \\(M\\) 可分解多个大因子和小因子，分解后可用中国剩余定理组合。
我不需求超大的因子的离散对数，而是做小因子的离散对数。
然后，用多个方程冗余的信息量，当它们的积已经超过总的模数，就能唯一推出。
对单个方程，使用 BSGS 算法，复杂度 \\(O(\sqrt{n})\\)。
因而，只要量级在 \\(10^{14}\\) 以下就都可算作小因子，
其计算量约为 \\(\sqrt{10^{14}}=10^{7}\\) ，可在 0.1 秒解出。
{{< sidenote >}} 保守计算，一个1GHz的CPU核每秒可以完成\\(10^8\\)次运算。 {{< /sidenote >}}
最后，把模数堆到 1024bit，即 \\(2^{1024}=10^{300}\\) 的水平。

具体而言，k 既是有在 \\(\mathbb{F}\_{p}\\) 上的解，又有在 \\(\mathbb{F}\_{q}\\) 上的解。
加上矩阵分解出的两个特征值，为它提供了更多的方程，冗余性更大。
这是该题可以使用 Pohlig-Hellman 算法的基础。


### Flag {#flag}

`hgame{1s_m@trix_d1p_rEal1y_sImpLe??}`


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

```text
🐲👝🐱👁👠👮👌👞👂🐬🐽🐡👎👮🐪🐿🐾👞🐨👕🐫👤👏👟👍👉🐲👑👍👀👔👭🐩👮🐾👏🐮👑🐨🐩🐠👯👡🐮👍🐨👒🐘🐨🐮👔👍🐸🐥🐡👇🐶👝👏👱🐺👀👌🐢🐦🐦👟👂👮👝🐡🐳🐰👒👄👡🐶👤👀👴🐯🐭🐛👱👎👫🐭🐢🐫👨👭👬👌👲👧🐘🐮👊👕👊👦🐥👎👈👟🐴👈🐭🐶👭🐥🐡🐽👓🐨👝👛🐡👕🐫🐡🐽👯👱👌👁👡🐫🐲🐡🐲🐟🐶👪🐭👳👌👖👲👡👈👯🐘👇🐫🐡👈🐰👕👡🐩👎👁🐳👒👡👣👨👞👞🐫👠👈🐽🐲👤🐩👎👂🐤👟🐬👤🐴👣👛👃👳🐽🐢👃👀🐨👧🐠👎🐹👓👢🐼🐳👁🐱👚🐳👭🐨👔👍🐠👥🐸🐱🐣🐸👖🐰👓🐬👄🐳👱👐👉🐢👝🐠🐤👯👀👎👥🐤👔🐨👊👊👃🐽👱🐪👱👚👍🐵🐶👎🐻👛🐤👂🐳🐾🐟🐨👢👍👥🐼👟👕👙👣🐡👣👭🐿👦🐩👂👬🐞🐢👋🐠👙🐶🐤👥👋🐲👱🐩👕🐝🐺🐯👴👍🐡🐦🐰👍🐨👋👔👤🐚🐻👐🐽👟🐴🐷👎🐴👫👀👤🐦👡🐥👡🐵🐸🐺👫👛👮👲🐬👯👌👔👙👉🐷🐺👁👅🐪👒👈👕👅🐯🐩🐝👰👚👌👂🐵🐽
```

图中有很多emoji，此是base100编码，解码得：

```text
;f:JiwUgK5F*Ww3HGg1^4mXhVR;ZVI]v2wGX7Z12)xj7V1[!17]VA.*P?fXzCIU+//hKwf*<9[Mj?mI}86$zWt6+4qvuU{p!7S^So.WQh=Q6?v.*F\1fd*^4*FxzUJj4;*;(?s6|U_{jQx!P4*Q9^j2WJ<[jlqgg4iQF;m2WK-h5m=ldL|F+LI1p)WB\kE<J:c<v1]V)nA:,A_9\5M<zYR+f)-xIWn-]1SSLFz3zcV>?WDd-K<G(1kVnEh^bl*lvHo2Ku'+T)b?-nT;z2^&C8}V*/9V1T]m#DYFh=@W=tIm/j.j>ACtdw{5xU]bR@CJN3[Q^N82&ycUK>F
```

此是base92编码，解码得：

```text
I2,2m&WS3Ref1kYdMa7yV$nTuL0#WO^VQieJQtC+UKV"0eIN%|R*%f,<>/$3>AS.7?0CfPrSZwNO;_=Eav!0lQC%TDLh1f.GVa~z:I9OGZ:U>wY/~>!@.3t3+6^W)R+H8p5d6RZ^WObkM:4z;5^*Z!Y.k7ifFBdK!(=d"IhHg7begz7aDyzdD$,4eZFf+z(F_7&ukKK;,v[VO?zFnqvzV6Q^)k[i:/`cPY(B[J.@:ObkDSo/.yio)9YY7C<hqi.ZUYnd2$<_t[OiI)C
```

此是 base 91编码，解码得：

```text
:3or^>#dFV@;SJ)@V[tsA2-DQ>&,j<@r,:&@ouJ\>&6ZK;H7O'@5Cqu@W"MJ<('>7<C]Y]:.I0^:KML%=)2nJ:2;^qAOpW^=u'9-AOfX<;DUd4;D9gZ:K:Rm<basG=Y``u<`N%3<EF-VA2/%GA5l_h@RXgRA4UN(;f5?D>#\?T<(9K#;D;c=:I]"O@8p9Q9gifC;H-7_AQ<8`@l%q";eoQ<>'a4X
```

此是ASCII85（base 85）编码，解码得：

```text
NzVsZU5PamFHbk9Kd1BXZk1yclY1cXN1ZlFrRUlGa3VibnBkTDJ3UGJUNG5rOWpBWktGNk5aeHlxZ2ZzeGRqR3FGR010OUZMVjBxY2NzVURiUWpmd1pudTZ4bEdzdHlCSnNhZTQ3TFJrR0h1OFh0aTVyMDlyRTJMeUduc3lSSkZWZzVa
```

此是 base 64 编码，解码得：

```text
75leNOjaGnOJwPWfMrrV5qsufQkEIFkubnpdL2wPbT4nk9jAZKF6NZxyqgfsxdjGqFGMt9FLV0qccsUDbQjfwZnu6xlGstyBJsae47LRkGHu8Xti5r09rE2LyGnsyRJFVg5Z
```

此是 base 62 编码，解码得：

```text
qwdppGyBigxSFkVMLq9hXT9Y3KoRWRw8vfG1ZAeR34KeX1AiVnYxv4GsT4rWmgQfrXB3L2xMH7WL6h3QJKJuN5nT1jHNrvi7SY
```

此是 base 58 编码，解码得：

```text
qwdppGyBigxSFkVMLq9hXT9Y3KoRWRw8vfG1ZAeR34KeX1AiVnYxv4GsT4rWmgQfrXB3L2xMH7WL6h3QJKJuN5nT1jHNrvi7SY
```

此是 base 45 编码，解码得：

```text
NBTWC3LFPNGDI6K7MFPXGTZRGFSF6ZRQOVXEIYKUNEYG47I=
```

此是 base 32 编码，解码得：

```text
hgame{L4y_a_sO11d_f0unDaTi0n}
```

你永远可以相信 <https://www.dcode.fr/> 为你搜索Misc题。


### Flag {#flag}

`hgame{L4y_a_sO11d_f0unDaTi0n}`


## shiori不想找女友 {#shiori不想找女友}


### 题目描述 {#题目描述}


### 解题思路 {#解题思路}

{{< figure src="/ox-hugo/_20260215-193305screenshot.png" >}}

该题目提供了一张图，上面存在一个黑白灰点阵。
大概可以看出，这点阵是横向排布的。所谓行优先矩阵也。
另一个细节是，这点阵最后一排的点数只有6个，
与前面几排的都不相同，所以这不是一个方阵。
另外，这也是一个 PNG 图片，意味着每个像素点都是无损读取的。
此题的目的就是要把这些点阵的内容分析出来。

你可以先尝试把上面所有的点都给读到，然后数点数有多少个，
再去把它排列为一个方阵，这是可能性最大的。
同时，这也把图片生成的可能性降为了因数分解。

![](/ox-hugo/_20260215-193403screenshot.png)
由图可以看出这些黑白点本身是有规律的分布的，
这就暗示了它可能是隐写的文本，而不是二维码。

为点阵做一个 Reshape，450x59，得到压缩包密码。

{{< figure src="/ox-hugo/_20260215-193229screenshot.png" >}}

压缩包解开后，我们得到了一张 JPG 图片。
这张图片很有意思，在 jpegview 里打开是黑的，
在<ruby>微软画图<rt>mspaint.exe</rt></ruby>里则是白的。
丢进 StegSolve 里，即可解出。
原来这张图把alpha透明通道打满了。只需要去除alpha留下rgb即可。

{{< figure src="/ox-hugo/_20260215-194141screenshot.png" >}}


### Flag {#flag}

`hgame{bec0use_lilies_are_7he_b1st}`


## Inverst on Matrix {#inverst-on-matrix}


### 题目描述 {#题目描述}

Invest in hints 3.0全新版本!

现在你有一个 25×25 的矩阵。

Hint 给出的内容是：将该矩阵按 从左到右、从上到下 的顺序划分为若干个 5×5 的子矩阵，并依次给出每个子矩阵按行优先（从左到右、从上到下）扁平化后的值。

例如：

1 pts 的 hint 对应给出 matrix[0:5, 0:5]子矩阵扁平化后的值。

2 pts 的 hint 对应给出 matrix[0:5, 5:10]子矩阵扁平化后的值。

...

6 pts 的 hint 对应给出 matrix[5:10, 0:5]子矩阵扁平化后的值。

以此类推，直到覆盖整个 25×25 矩阵。

NOTE: 解得的预期输入请使用hgame{}包裹，如预期输入为EXAMPLE，请提交hgame{EXAMPLE}。

9 12 16 17 18 19 20 23 24 25 3 8 10 13 14 21 22 1 4 5 7 11 15 2 6


### 解题思路 {#解题思路}

该题提供了许多零和一，即二值化的图像，他们可以组合成一张二维码点阵。
编写以下的代码，来从这些数据中提取结果。

```python
import numpy as np
import matplotlib.pyplot as plt

# 1. 这里需要你手动填入所有 Hint 的数据
# 格式： Hint编号: "数据字符串"
# 目前只填入了你给出的 Hint 1，其余的你需要从题目中复制过来
data_map = {
    1: "1 1 1 1 1 1 0 0 0 0 1 0 1 1 1 1 0 1 1 1 1 0 1 1 1",
    2: "1 1 0 1 1 0 1 0 1 1 0 1 0 1 0 0 1 0 0 0 0 1 0 0 1",
    3: "0 0 1 0 0 1 1 1 0 1 0 0 0 1 1 0 1 1 0 1 0 1 1 0 0",
    4: "0 0 0 1 1 0 0 0 1 0 1 1 0 1 0 1 1 0 1 0 0 0 0 1 0",
    5: "1 1 1 1 1 0 0 0 0 1 1 1 1 0 1 1 1 1 0 1 1 1 1 0 1",
    6: "1 0 0 0 0 1 1 1 1 1 0 0 0 0 0 0 0 1 1 1 1 0 1 0 0",
    7: "0 1 0 1 0 1 1 0 1 0 0 0 0 1 0 0 1 0 1 0 1 0 1 0 1",
    8: "0 0 1 1 0 1 0 1 0 1 0 1 1 1 1 0 0 1 0 0 0 1 0 0 1",
    9: "1 0 0 1 0 0 1 0 1 1 0 0 0 0 0 1 1 1 1 1 1 1 0 1 0",
    10: "0 0 0 0 1 1 1 1 1 1 0 0 0 0 0 0 0 1 1 1 0 1 0 1 1",
    11: "1 1 0 1 1 1 1 1 0 1 0 1 1 0 0 1 0 0 0 1 1 0 0 1 1",
    12: "1 1 0 1 1 0 0 1 1 0 1 1 0 1 0 0 0 0 0 1 1 1 1 1 0",
    13: "1 1 0 1 0 0 0 1 0 1 1 1 1 1 0 1 1 0 1 1 1 0 0 1 0",
    14: "1 1 1 0 1 0 0 0 0 1 1 0 1 0 1 1 1 0 1 0 0 0 0 1 0",
    15: "1 1 1 1 1 1 0 0 0 1 1 0 0 0 1 0 0 0 1 0 0 1 0 0 1",
    16: "1 0 1 0 1 1 0 1 0 1 0 0 0 0 0 1 1 1 1 1 1 0 0 0 0",
    17: "0 0 0 1 0 0 1 0 1 1 0 0 0 1 0 1 1 0 0 0 0 1 0 0 0",
    18: "1 1 1 0 1 0 0 1 1 1 1 0 0 0 1 1 1 0 0 1 0 1 1 1 1",
    19: "0 1 1 1 1 0 1 1 1 1 0 1 0 0 0 1 1 0 1 0 1 1 0 0 0",
    20: "0 0 0 1 0 1 1 0 1 1 1 1 1 1 1 1 1 0 1 1 1 0 0 1 1",
    21: "1 0 1 1 1 1 0 1 1 1 1 0 1 1 1 1 0 0 0 0 1 1 1 1 1",
    22: "0 1 0 1 1 0 1 0 1 1 0 1 0 1 0 0 1 0 0 1 1 1 0 0 1",
    23: "1 1 0 1 0 1 0 0 1 1 1 1 0 0 1 1 0 1 1 0 1 0 0 0 1",
    24: "1 1 1 1 1 0 0 0 1 1 1 0 1 1 1 1 0 1 0 1 0 1 0 0 0",
    25: "1 0 0 0 0 0 0 1 0 1 0 0 1 0 1 0 1 0 0 1 0 0 1 1 1"
}

def solve():
    # 初始化 25x25 的全 0 矩阵
    full_matrix = np.zeros((25, 25), dtype=int)

    # 检查数据是否完整
    if len(data_map) < 25:
        print(f"警告: 目前只填入了 {len(data_map)}/25 个块的数据，生成的二维码将不完整。")

    # 遍历 1 到 25
    for hint_id in range(1, 26):
        if hint_id not in data_map:
            continue

        # 获取原始字符串数据并转为列表
        raw_str = data_map[hint_id]
        vals = list(map(int, raw_str.strip().split()))

        # 将扁平数据转为 5x5 子矩阵
        sub_block = np.array(vals).reshape(5, 5)

        # 计算该子块在大矩阵中的起始坐标
        # 索引从 0 开始，所以 hint_id - 1
        # 行索引：整除 5 (0, 0, 0, 0, 0, 1, 1...)
        # 列索引：模 5 (0, 1, 2, 3, 4, 0, 1...)
        row_start = ((hint_id - 1) // 5) * 5
        col_start = ((hint_id - 1) % 5) * 5

        # 填入大矩阵
        full_matrix[row_start : row_start+5, col_start : col_start+5] = sub_block

    # 可视化输出
    print("矩阵重组完成，正在绘制...")

    # 使用 Matplotlib 显示
    # 二维码通常 1 是黑，0 是白，但有时 CTF 题会反色，
    # cmap='gray' 时 0是黑, 1是白。如果扫不出来，尝试加上 _r (gray_r) 反转颜色
    plt.figure(figsize=(5, 5))
    plt.imshow(full_matrix, cmap='gray_r', interpolation='nearest')
    plt.axis('off')
    plt.title("Reconstructed QR Code")
    plt.show()

    # 简单的控制台打印预览 (1打印为黑色块，0打印为空格)
    for row in full_matrix:
        line = ""
        for val in row:
            line += "██" if val == 1 else "  "
        print(line)

if __name__ == "__main__":
    solve()
```

{{< figure src="/ox-hugo/_20260215-194505screenshot.png" >}}

然而这个图像的构建的完成度需要你提供分数，比较心痛。
这题可以分析一下二维码的冗余度，看看可以放掉几个子矩阵。
比如至少左上、左下、右上的3个定位框可以去除，我们手动构建就好了。
后续分析可能需要结合二维码的原理编写题目，
比如用二维码的冗余度回避昂贵的子矩阵。以后再说。


### Flag {#flag}

`hgame{W0RTH_1T?}`


## [REDACTED] {#redacted}


### 题目描述 {#题目描述}

兔兔说她对一份机密文件进行了“完美的”脱敏处理。还好你在发送之前检查了一下。

提交说明： 附件中包含四段敏感字符串，格式为 \`[1-4]:.+\`。用下划线字符 \`_\` 连接去掉序号的四段字符串，包裹 \`hgame{}\` 后提交。例如，若四段敏感字符串分别为 \`1:Example\`、\`2:Redacted\`、\`3:Secret\`、\`4:Strings\_!\`，则提交的 flag 为 \`hgame{Example_Redacted_Secret_Strings\_!}\`。


### 解题思路 {#解题思路}

一份被加了黑幕的pdf，有点像Epstein文件一样，该遮的没遮掉。

PDF，EPS，其源头是 PostScript 指令，专用于输出打印级别的文档。
其特点是可读，但难以写文件，这也是印刷需求的一部分。
也因此，如果只是加了块黑幕而没有删去其元素，实际上没有删除文字对象。

Part 1: 简单移除黑幕，便能看到Flag的第一部分。

{{< figure src="/ox-hugo/_20260216-084612screenshot.png" >}}

Part 2: 移除黑幕，是一块 jwt token。
其原理是 base64, 可解码出第二部分。

{{< figure src="/ox-hugo/_20260216-084859screenshot.png" >}}

Part 3: 图像的隐写，可以先从 PDF 里提取出图片。
然后用 stegsolve 做简单变换，提取出秘密。

{{< figure src="/ox-hugo/_20260216-085603screenshot.png" >}}

Part 4: 从历史记录里找回flag。
特别地，PDF使用增量更新[^fn:3]，而非全量更新。
一次“增量更新”通常表现为：在文件末尾 **追加** 以下结构：

1.  新/被修改的对象(obj)
2.  新的交叉引用表 ~xref~（或 xref stream）
3.  新的 `trailer`
4.  新的 `startxref` + `%%EOF`

关键点：旧的对象和旧的 xref 并不会被物理删除，而是留在文件前半部分；
阅读器会从最后一个 `startxref` 开始解析，遇到 `trailer` 里的 `/Prev` 时才会回溯到上一个版本的 xref（用于合并历史引用表）。

这也是为什么“删页/删文本”在增量更新里经常只是“逻辑删除”：新的页树不再引用旧页对象，但旧页对象的字节仍然留在文件里。


### Flag {#flag}

`hgame{PAR4D0X_AllCl3arToPr0ceed_Sh4m1R_}`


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

[^fn:1]: GCD 同态攻击：好;
[^fn:2]: 使用位翻转预言机，以 \\(plain := 2\\) , \\(C\_{x}=2^{e\oplus 2^{x}}\mod n\\)。
    其中 \\(e\in\\{0,1\\}^{50}\\) ，则翻转位 \\(x\in[0,49]\\) 。

    由于 \\(e\\) 是奇数，则我们已知 \\(e\\) 的第0位是1，翻转是1变作0，
    \\(e\oplus 1 = e-1\\) 。
    令 \\(x:=0\\) ，则输出 \\(C\_{0}=2^{e-1}\\) ，我们知道 \\(\color{red}2^{e}=2C\_{0}\\) 。
[^fn:3]: PDF 的设计目标之一是：可以被“追加式地”修改，而不必重写整个文件。典型场景：

    -   电子签名/审批：签名后追加一段修改记录，保持原始字节不变便于校验。
    -   注释、表单填写：只追加改动部分，保存快、也更安全。
    -   大文件编辑：避免全量重写带来的时间/空间成本。
