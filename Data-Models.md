# Data Models
Database tables Schema design
***
### Geo Ids table
> **geo_ids**
***
| id (_PK_)  | geo_id (_FK_) | geo_data (_json_) |
| ------------- | ------------- | ------------- |
| 1  | 89d864f50bb864fb79fb5672f51da53991bc92e12c61f9222d5e35cd5ad52c0c  | "{\"8\": [\"39191\"], \"13\": [\"391905dc\", \"39190674\"], 15, 18, 19, 20}"  |
| 2  | 37d63ebdd421fb7fcb966002ea78ad1df2d4a555105eb31fe12ac7fa6f329930  | "{\"8\": [\"39191\"], \"13\": [\"391905d4\"], 15, 18, 19, 20}"  |
| 3  | 37db37702822e0724cf6e3383f7d2aaa532f3b5a45fb40282bbba6f75ef46eb2  | "{\"8\": [\"39191\"], \"13\": [\"39190664\", \"3919067c\"], 15, 18, 19, 20}"  |
| 4  | da2504ff0e16a77ad5d86d0c4bd6f21fcd33c69ce78cb6c03d0245ab719c22b5  | "{\"8\": [\"39191\"], \"13\": [\"39190674\", \"3919067c\"], 15, 18, 19, 20}"  |

> _geo_id_ is the foreign key from the middle table

> _geo_data_ is the json string containing the keys as resolution levels and values as the S2 cell tokens