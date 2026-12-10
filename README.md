# iOS Shell Traps

在 iOS 沙箱 shell 里踩到的 10 个坑。全部是同一类事故：**命令没报错，环境却骗了你。**

你以为是代码写错了，其实是你脚下的机器和文档里那台不是一回事。

每条四栏：现象 / 错误理解 / 正确判法 / 可粘贴命令。命令下面贴的是原样输出，不是回忆。

## 先说边界，省得你白折腾

- 测试环境是一台跑在 iOS 上的沙箱 shell（DSH iOS），很多常用命令是桩实现。
- 你在桌面 Linux / macOS 上试，**大部分条目不会复现**——这很正常，这些坑只在受限制的环境里出现。
- 所以价值不在「知道这 10 条」，在「知道该怀疑什么，以及用一条命令把怀疑验掉」。

取数时刻：2026-12-09 06:34 +07。8 条本轮实跑，2 条（第 5、6 条的 409/403 报文）没联网重打真实接口，判法来自之前的调用记录，文末单列。

---

## 1. `test -w` 说可写，其实写不进去

**现象**
```
$ test -w /etc/hosts && echo "test -w => 可写" || echo "test -w => 不可写"
test -w => 可写
```
**错误理解**：能写。
**正确判法**：bash 内建 `test -w` 在本机是假阳。判可写只信 node 的 errno，且 `ENOENT`（不存在）与 `EPERM`（权限拒绝）要分开写，不能混成一句「不可写」。
```
$ node -e "const fs=require('fs');try{fs.accessSync('/etc/hosts',fs.constants.W_OK);console.log('可写')}catch(e){console.log('不可写 '+e.code)}"
不可写 EPERM
```

## 2. `grep -I` 的报错退出码与「真无命中」同为 1

**现象**
```
$ grep -I hello /tmp/g2.txt 2>/dev/null; echo "A rc=$?"
A rc=1
$ grep zzz /tmp/g2.txt 2>/dev/null; echo "B rc=$?"
B rc=1
```
**错误理解**：「rc=1 就是没找到」，于是把「参数非法」当成了「内容里没有」→ 假阴性，静默漏行。
**正确判法**：本机 grep 不认 `-I`（也不认 `-a`），**必须保持 stderr 可见**；报错与真无命中靠 stderr 区分，不能只看退出码。要数行数用 `grep -c` 并核对总数。
```
$ grep -I hello /tmp/g2.txt
grep: invalid option -- 'I'
$ grep -c hello /tmp/g2.txt
1
```

## 3. `/dev/tcp` 连得上 ≠ 端口开

**现象**
```
$ (echo > /dev/tcp/127.0.0.1/1) && echo "rc=0 => 判为开" || echo "rc!=0"
rc=0 => 判为开
```
**错误理解**：端口 1 是开着的。
**正确判法**：本机 `/dev/tcp` 是桩实现，永远假阳。用真 socket 连。
```
$ node -e "const net=require('net');const s=net.connect(1,'127.0.0.1');s.setTimeout(1500);s.on('connect',()=>{console.log('开');s.destroy()});s.on('error',e=>console.log('连不上 '+e.code));s.on('timeout',()=>{console.log('超时');s.destroy()})"
连不上 ECONNREFUSED
```

## 4. 本机 git 是 libgit2 封装，不是官方 git

**现象**
```
$ git --version
git version 2.47.0 (libgit2 1.9.7; DSH iOS)
```
**错误理解**：这是标准 git，行为应该和文档一致。
**正确判法**：看到 `libgit2 … DSH iOS` 就说明是封装层，**凭据、代理、钩子的行为都可能不同**。先用 `--version` 认门；遇到「同一凭据 curl 能过、git 过不去」时先怀疑封装层，别急着改令牌。
```
$ git config --get credential.helper; echo "rc=$?"
rc=1
```

## 5. 空仓库直接建 blob 报 409

**现象**：对还没有首个提交的仓库调建 blob 接口 → `409`。
**错误理解**：令牌没权限。
**正确判法**：409 是**状态冲突**不是鉴权失败；空仓库先建首个提交，再建 blob。鉴权失败是 401/403，别把 409 归到权限上。
**可粘贴命令**（只读验凭据层是通的）：
```
$ git ls-remote https://github.com/git/git.git HEAD
dbf0ae4b031f87a2770f0f1c1d9c7db24354236f	HEAD
```

## 6. 细粒度令牌「有效」≠「权限够」

**现象**：同一枚令牌对某仓库能读，建仓库/建 gist 一律 403。
**错误理解**：令牌能读就说明令牌没问题，403 是服务端故障。
**正确判法**：403 是**这一个动作**缺权限，不是令牌失效。判令牌有效只看「读」能不能过；写类动作要单独验，别合并成一句「令牌有效」。
**可粘贴命令**：同上 `git ls-remote` 验读通道；写类动作另验并分别记录。

## 7. 退出码 0 ≠ 内容写进去了

**现象**
```
$ node -e "process.exit(0)" > /tmp/g7b.txt; echo "rc=$? 内容=[$(cat /tmp/g7b.txt)] 字节=$(wc -c < /tmp/g7b.txt)"
rc=0 内容=[] 字节=0
```
**错误理解**：rc=0 就是写成功了。
**正确判法**：退出码只管「程序有没有崩」，不管「内容对不对」。**取数必须在改完之后**再读一次内容（字节数或 md5），rc 与内容分开验。
```
$ node -e "process.stdout.write('A')" > /tmp/g7.txt; echo "rc=$? 内容=$(cat /tmp/g7.txt) 字节=$(wc -c < /tmp/g7.txt)"
rc=0 内容=A 字节=1
```

## 8. 管道把真实退出码吃掉

**现象**
```
$ node -e "process.exit(3)" | head -1; echo "只看 $? = $?"
只看 $? = 0
```
**错误理解**：脚本退出码是 0，一切正常。
**正确判法**：`$?` 拿到的是管道**最后一个**命令的退出码。要脚本本人的，用 `PIPESTATUS[0]`，或 `set -o pipefail`，或干脆不接管道。
```
$ set -o pipefail; node -e "process.exit(3)" | head -1; echo "pipefail 后 $? = $?"; set +o pipefail
pipefail 后 $? = 3
```

## 9. 相对路径跨根失效

**现象**
```
$ cat /tmp/root2/sub/f.txt
cat: /tmp/root2/sub/f.txt: No such file or directory
$ cat /tmp/root1/sub/f.txt
X
```
**错误理解**：同一个项目，路径写一半也能找到。
**正确判法**：项目文件分属不同根时，半截路径等于写了个不存在的地址。**脚本里一律写绝对路径**，报路径也报全。

## 10. 打包前不信「我拷全了」，且本机没有 zip

**现象**
```
$ tar -czf /tmp/g9.tgz -C /tmp g9; tar -tzf /tmp/g9.tgz
g9/
g9/data/
g9/data/.DS_Store
g9/data/a.txt
g9/empty/
```
**错误理解**：打包会把垃圾滤掉、空目录会自动跳过。
**正确判法**：tar 原样收 `.DS_Store` 与空目录，打包前先 `-tzf` 列清单核对。
另外本机**没有 zip**：
```
$ zip -r /tmp/g10.zip /tmp/g9; echo "rc=$?"
bash: zip: command not found
rc=127
```
**正确判法**：先 `command -v` 再写脚本。本机可用：`tar`/`gzip`/`md5sum`/`sha256sum`；没有：`zip`/`unzip`。

---

## 两条我没能重现的

第 5、6 条的 `409` / `403` 报文，本轮没有联网重打真实接口，所以「报文长什么样」这一层**没能重现**；判法来自此前实际调用留下的记录。其余 8 条全部本轮实跑，输出原样。

不藏这件事，因为这份东西的价值就是「可复跑」。有一条不可复跑，就说一条。

## 怎么用

1. 先读「现象」那栏——如果你见过这一幕，这条就是给你的。
2. 照着「可粘贴命令」在自己机器上跑一遍。**别信我说的，信你机器跑出来的。**
3. 跑出来不一样，那条对你就作废，不用硬套。

## License

MIT。自己用、在别处引用结论都行。
