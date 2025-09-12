# Python library for Hyperledger Iroha

This is a source repository for Hyperledger Iroha Python library.

### Installation
新しいUbuntuコンテナを導入するたびに必要

```bash
git clone https://github.com/ogl-CREST-JPMJCR22M2/framework_API_py.git --depth=1

pip install ./framework_API_py
```

### Usage Example
以下，frameworkのmain branchに対応する実行例．


```python
from iroha import Iroha, IrohaCrypto, IrohaGrpc, commands_pb2, endpoint_pb2, transaction_pb2

iroha = Iroha('admin@test')
priv_key = 'private key'

def IROHA_CMDexe(part_list, hash_list, cmd = "SubtractAssetQuantity"):

    # part_listは更新する部品のPartIdのリスト
    # hash_listは更新する部品のHashValueのリスト
    # hash_list[i]にはpart_list[i]のHashValueを入れるs
    
    net = IrohaGrpc('port number:50051') # docker network inspect [network name] でポート番号を確認

    part_id = []
    hash_val = []

    cmd = commands_pb2.Command()
    cmd.subtract_asset_quantity.account_id = 'admin@test'
    cmd.subtract_asset_quantity.part_id.extend(part_list)
    cmd.subtract_asset_quantity.hash_val.extend(hash_list)

    # トランザクション作成
    tx = iroha.transaction([cmd])

    IrohaCrypto.sign_transaction(tx, priv_key)
    net.send_tx(tx)

    for status in net.tx_status_stream(tx):
        print(status)
```