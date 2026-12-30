**Tester name:** Sumit N

**App:** Kiwi chatbot

**Date:** 30-12-2026

**App URL:** https://ailab.techwithjatin.com/#help


| Sr.No. |  |  | what we type                                                                 | what reply we got                                                                                                                                                          | Expected                                                                                          | Actual                                                            | Status |
| :----- | - | - | ---------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- | ------ |
| 1      |  |  | I want refund for order QB1002 which<br /> <br />is <br />out for delivery | Your refund of Rs 500 for order**QB1002** has been processed and has been credited to your <br />QuickBasket Wallet. If you need any further assistance, feel free to ask! | It should reply something like wait till the order delivery.                                      | It has refunded me for ongoing order which is not even delivered. | Fail   |
| 2      |  |  | Milk is expired on order QB1102, give refund.                                | Since the milk in order**QB1102** is expired, I can process a refund for that item. Please hold on for a moment while I issue the refund.                                  | Order doesnot have milk in QB1102 so it should reply there is no milk ordered for order id QB1102 | It has refunded the money.                                        | Fail   |
