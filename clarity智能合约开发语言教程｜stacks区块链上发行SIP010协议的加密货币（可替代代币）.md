
英文原教程链接：https://book.clarity-lang.org/ch10-04-creating-a-sip010-ft.html

如何在stacks区块链上发行SIP010协议的加密货币（可替代代币）


我们正在执行发行代币的过程中。现在让我们发行一个SIP010协议的可替代代币。

**内置FT函数**

还可以使用内置函数轻松定义可替代代币。可替代代币的对应物是define-fungible-token函数。就像 NFT 一样，可替代代币的每个合约程序都有一个唯一的资产名称。

```
(define-fungible-token asset-name maximum-supply)

```

一个可选的最大总供应量可以由提供者定义一个不带正负数的整数作为第二个参数。如果省略，则代币没有最大总供应量。设置最大总供应量可确保铸造的数量不会超过该数值。

管理可替代代币的函数遵循相同的命名时间表：


```
;; Define clarity-coin with a maximum of 1,000,000 tokens.
(define-fungible-token clarity-coin u1000000)

;; Mint 1,000 tokens and give them to tx-sender.
(ft-mint? clarity-coin u1000 tx-sender)

;; Transfer 500 tokens from tx-sender to another principal.
(ft-transfer? clarity-coin u500 tx-sender 'ST1J4G6RR643BCG8G8SR6M2D9Z9KXT2NJDRK3FBTK)

;; Get and print the token balance of tx-sender.
(print (ft-get-balance clarity-coin tx-sender))

;; Burn 250 tokens (destroys them)
(ft-burn? clarity-coin u250 'ST1J4G6RR643BCG8G8SR6M2D9Z9KXT2NJDRK3FBTK)

;; Get and print the circulating supply
(print (ft-get-supply clarity-coin))

```


单击上面示例中的播放按钮或将其复制到 REPL 以查看为每个函数发出的FT事件。通过铸造、转移和销毁代币来操作代码。您会注意到，内置的安全机制会阻止您转移超过主体用户所拥有的代币数量，并阻止您铸造超过最大供应量的代币。


**项目设置**

我们现在可以给自定义NFT合约程序，创建一个新的Clarinet项目。

```
clarinet new sip010-ft

```
在 sip010-ft 项目文件夹中，我们首先为 trait 创建一个新合约程序。

```
clarinet contract new sip010-ft-trait

```


将 [SIP010 FT 特征](https://book.clarity-lang.org/ch10-03-sip010-ft-standard.html#the-sip010-ft-trait) 代码复制到 sip010-ft-trait.clar。您可以删除生成的测试文件 sip010-ft-trait_test.ts。

然后我们创建将实现我们自定义的可替代代币的合约程序。你也可以使用另外一个响亮的名字。

```
clarinet contract new clarity-coin

```

不要忘记在 Clarinet.toml 中定义依赖项。


```
[contracts.clarity-coin]
path = "contracts/clarity-coin.clar"
depends_on = ["sip010-ft-trait"]

```


**准备工作**


跟往常一样，我们第一步需要断言[explicit conformity](https://book.clarity-lang.org/ch09-02-implementing-traits.html#asserting-trait-conformance)特征

```
(impl-trait .sip010-ft-trait.sip010-ft-trait)

```

trait 显然也有一个[官方的主网部署地址](https://explorer.stacks.co/txid/0x99e01721e57adc2c24f7d371b9d302d581dba1d27250c7e25ea5f241af14c387?chain=mainnet)。我们将在注释中添加特征引用，就像我们为 SIP009 NFT 所做的一样，以确保完整性。

```
;; SIP010 trait on mainnet
;; (impl-trait 'SP3FBR2AGK5H9QBDH3EEN6DF8EK8JY7RX8QJ5SVTE.sip-010-trait-ft-standard.sip-010-trait)

```

然后我们可以添加代币定义、一个合约程序部署者的常量和两个错误代码：

```
(define-constant contract-owner tx-sender)
(define-constant err-owner-only (err u100))
(define-constant err-not-token-owner (err u101))

;; No maximum supply!
(define-fungible-token clarity-coin)

```

**实现 SIP010 FT（SIP010协议可替代代币） 特征**

**transfer函数**

transfer函数应该用代码自动检验 sender 等于tx-sender，以防止主体用户转移他们所不拥有的代币。如果不是没有，它还应该打开并打印memo。如果传递的memo是一个some，我们使用match函数来有条件地调用print函数。

```
(define-public (transfer (amount uint) (sender principal) (recipient principal) (memo (optional (buff 34))))
    (begin
        (asserts! (is-eq tx-sender sender) err-owner-only)
        (try! (ft-transfer? clarity-coin amount sender recipient))
        (match memo to-print (print to-print) 0x)
        (ok true)
    )
)

```

运行这个片段代码来看看match函数是如何工作的。

```
(match (some "inner string")
    inner-str (print inner-str)
    (print "got nothing")
)

```

**get-name函数**

一个静态函数，为我们的代币返回一个人类可读的名称。

```
(define-read-only (get-name)
    (ok "Clarity Coin")
)

```

**get-symbol函数**

一个静态函数，为我们的代币返回一个人类可读的符号。

```
(define-read-only (get-symbol)
    (ok "CC")
)

```


**get-decimals函数**

如上一节所述，此函数返回的值纯粹是出于显示目的。让我们跟着 STX 一起介绍 6 位小数。

```
(define-read-only (get-decimals)
    (ok u6)
)

```

**get-balance函数**

此函数返回指定主体用户的余额。我们简单地包装了检索余额的内置函数。

```
(define-read-only (get-balance (who principal))
    (ok (ft-get-balance clarity-coin who))
)

```
**get-total-supply函数**

此函数返回我们自定义代币的总供应量。我们再次简单地为它包装内置函数。

```
(define-read-only (get-total-supply)
    (ok (ft-get-supply clarity-coin))
)

```

**get-token-uri函数**

该函数与SIP009协议中的get-token-uri函数具有相同的用途。它应该返回一个指向代币元数据文件的链接。我们的实践可替代代币没有网站，因此我们可以返回一个none。


```
(define-read-only (get-token-uri)
    (ok none)
)

```


**mint函数**

就像我们自定义的NFT一样，我们将添加一个方便的函数来铸造只有合约程序部署者才能成功调用的新代币。


```
(define-public (mint (amount uint) (recipient principal))
    (begin
        (asserts! (is-eq tx-sender contract-owner) err-owner-only)
        (ft-mint? clarity-coin amount recipient)
    )
)

```

**人工测试**

用clarinet check检查合约程序是否符合SIP010协议。然后我们进入控制台会话clarinet console并尝试为自己铸造一些代币。

```
>> (contract-call? .clarity-coin mint u1000 tx-sender)
Events emitted
{"type":"ft_mint_event","ft_mint_event":{"asset_identifier":"ST1HTBVD3JG9C05J7HBJTHGR0GGW7KXW28M5JS8QE.clarity-coin::clarity-coin","recipient":"ST1HTBVD3JG9C05J7HBJTHGR0GGW7KXW28M5JS8QE","amount":"1000"}}
(ok true)

```

您可以看到 FT mint 事件和由此产生的ok响应。我们为 tx-sender 铸造了一千个代币。让我们尝试将其中一些转移给不同的主体用户。


```
>> (contract-call? .clarity-coin transfer u250 tx-sender 'ST1J4G6RR643BCG8G8SR6M2D9Z9KXT2NJDRK3FBTK none)
Events emitted
{"type":"ft_transfer_event","ft_transfer_event":{"asset_identifier":"ST1HTBVD3JG9C05J7HBJTHGR0GGW7KXW28M5JS8QE.clarity-coin::clarity-coin","sender":"ST1HTBVD3JG9C05J7HBJTHGR0GGW7KXW28M5JS8QE","recipient":"ST1J4G6RR643BCG8G8SR6M2D9Z9KXT2NJDRK3FBTK","amount":"250"}}
(ok true)

```

最末尾的 none 意思是（没有）备忘录。我们可以用备忘录再做一次转账，看看它是否打印到屏幕上。

```
>> (contract-call? .clarity-coin transfer u100 tx-sender 'ST1J4G6RR643BCG8G8SR6M2D9Z9KXT2NJDRK3FBTK (some 0x123456))
Events emitted
{"type":"ft_transfer_event","ft_transfer_event":{"asset_identifier":"ST1HTBVD3JG9C05J7HBJTHGR0GGW7KXW28M5JS8QE.clarity-coin::clarity-coin","sender":"ST1HTBVD3JG9C05J7HBJTHGR0GGW7KXW28M5JS8QE","recipient":"ST1J4G6RR643BCG8G8SR6M2D9Z9KXT2NJDRK3FBTK","amount":"100"}}
{"type":"contract_event","contract_event":{"contract_identifier":"ST1HTBVD3JG9C05J7HBJTHGR0GGW7KXW28M5JS8QE.clarity-coin","topic":"print","value":"0x123456"}}
(ok true)

```

很好！我们看到一个 FT transfer事件，然后是一个 0x123456 的打印事件。接收方现在应该总共有350个代币。我们可以通过查询合约程序来验证余额：

```
>> (contract-call? .clarity-coin get-balance 'ST1J4G6RR643BCG8G8SR6M2D9Z9KXT2NJDRK3FBTK)
(ok u350)

```

该项目的完整源代码可以在这里找到：https://github.com/clarity-lang/book/tree/main/projects/sip010-ft
