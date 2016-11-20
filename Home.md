## TODO

- Write README.md
- Introduce what is this project
- Use some picture
- Docker tutorial, link to https://github.com/PhyrexTsai/hyperledger-docker
- REST API call example
- Fix typo on docker and this project


## Questions

- 對於查詢 table 有 reference 的設計模式，假設要查 campaign 有多少 contributor, contributor 有 donate 哪些 campaign
    - 透過建立特殊的 key 值來存取？這樣可能會增加 chaincode 寫入的 loading
- stub.rangeQueryState 看起來應該是利用前字串與後字串進行查詢，類似 startWith, endWith?
- 針對"搜尋"機制要怎麼設計，應該只有針對 state 可以利用 key 去比對
- 怎麼在 ChaincodeBase, ChaincodeStub 內存取 Member 的權限，這邊需要對於各個使用者的存取權限進行控管，否則需要將此部份設計到 chain 外