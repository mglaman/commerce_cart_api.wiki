```
curl -X POST \
  'http://localhost:32775/cart/items?_format=json' \
  -H 'Content-Type: application/json' \
  -d '[{    "purchased_entity": "6",    "quantity": "1"}]'
```

```
[
    {
        "order_id": [
            {
                "value": 7
            }
        ],
        "uuid": [
            {
                "value": "d0e68a71-780d-422e-b951-5ffc980bd296"
            }
        ],
        "order_number": [],
        "store_id": [
            {
                "target_id": 1,
                "target_type": "commerce_store",
                "target_uuid": "9f91fc5b-e26c-455d-b041-9cf9e57586fb",
                "url": "/store/1"
            }
        ],
        "total_price": [
            {
                "number": "122.00",
                "currency_code": "USD"
            }
        ],
        "order_items": [
            {
                "order_item_id": [
                    {
                        "value": 26
                    }
                ],
                "uuid": [
                    {
                        "value": "ec920271-51f7-4869-8e8f-46bdd733ba58"
                    }
                ],
                "type": [
                    {
                        "target_id": "physical_product_variation",
                        "target_type": "commerce_order_item_type",
                        "target_uuid": "7a6b2d03-e581-4f2b-9c4e-81f870b0952d"
                    }
                ],
                "purchased_entity": [
                    {
                        "target_id": 21,
                        "target_type": "commerce_product_variation",
                        "target_uuid": "a85c24fe-c0fc-43ca-a1a9-cb2eaeed62be"
                    }
                ],
                "title": [
                    {
                        "value": "24\" x 36\" Hot Air Balloons"
                    }
                ],
                "quantity": [
                    {
                        "value": "2.00"
                    }
                ],
                "unit_price": [
                    {
                        "number": "35.00",
                        "currency_code": "USD"
                    }
                ],
                "total_price": [
                    {
                        "number": "70.00",
                        "currency_code": "USD"
                    }
                ]
            },
            {
                "order_item_id": [
                    {
                        "value": 27
                    }
                ],
                "uuid": [
                    {
                        "value": "ac0a2890-38ab-4332-8425-8df7f1458552"
                    }
                ],
                "type": [
                    {
                        "target_id": "physical_product_variation",
                        "target_type": "commerce_order_item_type",
                        "target_uuid": "7a6b2d03-e581-4f2b-9c4e-81f870b0952d"
                    }
                ],
                "purchased_entity": [
                    {
                        "target_id": 6,
                        "target_type": "commerce_product_variation",
                        "target_uuid": "bea5ef34-3be5-4f8c-9473-500166cd90eb"
                    }
                ],
                "title": [
                    {
                        "value": "Drupal Commerce Hoodie - Green, Large"
                    }
                ],
                "quantity": [
                    {
                        "value": "1"
                    }
                ],
                "unit_price": [
                    {
                        "number": "52.00",
                        "currency_code": "USD"
                    }
                ],
                "total_price": [
                    {
                        "number": "52.00",
                        "currency_code": "USD"
                    }
                ]
            }
        ]
    }
]
```