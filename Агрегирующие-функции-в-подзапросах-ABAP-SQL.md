Пусть у нас есть следующая модель данных (прообраз сбытовых VBAK-VBAP-BUT000).

**Структура таблицы ZSLS_ORD_H**
| Поле| Тип | Комментарий |
| --- | --- | --- |
| ID_NUM | CHAR(10) | Номер заказа, Ключ |
| PARTNER | CHAR(10) | ID-клиента |
| NUM_EXT | CHAR(35) | Внешний номер заказа |

**Структура таблицы ZSLS_ORD_I**
| Поле| Тип | Комментарий |
| --- | --- | --- |
| ID_NUM | CHAR(10) | Номер заказа, Ключ |
| ITEM_NUM | CHAR(10) | Номер позиции, Ключ |
| PROD_ID |  | Номер продукта |
| PRICE |  | Цена |
| QUAN |  | Кол-во |
| UOM |  | Единица измерения |

**Структура таблицы ZPARTNER_H**
| Поле| Тип | Комментарий |
| --- | --- | --- |
| PARTNER | CHAR(10) | ID-клиента, Ключ |
| PARTNER_NAME | CHAR(200) | Наименование клиента |


Таблицы заполнены с помощью метода ниже.

<details>  
<base target="_blank">
<summary>Show update by function (without the utility AnyTabUpdateTask)</summary>

```ABAP
  METHOD _prepare_tabs.

    DATA lt_ord_h TYPE STANDARD TABLE OF zsls_ord_h.
    DATA lt_ord_i TYPE STANDARD TABLE OF zsls_ord_i.
    DATA lt_partner_h TYPE STANDARD TABLE OF zpartner_h.

    lt_ord_h = VALUE #(
    ( id_num = '1001' partner = '2001' num_ext = 'EXT_NUM_FOR_1001' )
    ( id_num = '1002' partner = '2002' num_ext = 'EXT_NUM_FOR_1002' )
    ( id_num = '1003' partner = '2003' num_ext = 'EXT_NUM_FOR_1003' ) ).

    lt_ord_i = VALUE #(
    ( id_num = '1001' item_num = '1' prod_id = 'PRODUCT_91' price = '20'
        quan = 5  uom = 'PC' total = 100 waers = 'RUB' )
    ( id_num = '1001' item_num = '2' prod_id = 'PRODUCT_92' price = '25'
        quan = 6  uom = 'PC' total = 150 waers = 'RUB' )
    ( id_num = '1001' item_num = '3' prod_id = 'PRODUCT_93' price = '15'
        quan = 7  uom = 'PC' total = 105 waers = 'RUB' )

    ( id_num = '1002' item_num = '1' prod_id = 'PRODUCT_81' price = '20'
        quan = 3  uom = 'PC' total = 60 waers = 'RUB' )
    ( id_num = '1002' item_num = '2' prod_id = 'PRODUCT_82' price = '30'
        quan = 8  uom = 'PC' total = 240 waers = 'RUB' )
    ( id_num = '1002' item_num = '3' prod_id = 'PRODUCT_83' price = '40'
        quan = 4  uom = 'PC' total = 120 waers = 'RUB' )

    ( id_num = '1003' item_num = '1' prod_id = 'PRODUCT_71' price = '33'
        quan = 7  uom = 'PC' total = 231 waers = 'RUB' )
    ( id_num = '1003' item_num = '2' prod_id = 'PRODUCT_72' price = '23'
        quan = 15  uom = 'PC' total = 345 waers = 'RUB' )
    ).

    lt_partner_h = VALUE #(
     ( partner = '2001' partner_name = 'ООО Полезное оборудование' )
     ( partner = '2002' partner_name = 'ЗАО Тюльпанчик' )
     ( partner = '2003' partner_name = 'ПАО Простоцарский банк' )
    ).

    MODIFY zsls_ord_h FROM TABLE lt_ord_h.
    MODIFY zsls_ord_i FROM TABLE lt_ord_i.
    MODIFY zpartner_h FROM TABLE lt_partner_h.

    COMMIT WORK.

  ENDMETHOD.
```
</details> 
