# ApiV1AlertsRulesRuleIdDeleteRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**owner_address** | **str** |  | 

## Example

```python
from bridge_watch_client.models.api_v1_alerts_rules_rule_id_delete_request import ApiV1AlertsRulesRuleIdDeleteRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ApiV1AlertsRulesRuleIdDeleteRequest from a JSON string
api_v1_alerts_rules_rule_id_delete_request_instance = ApiV1AlertsRulesRuleIdDeleteRequest.from_json(json)
# print the JSON string representation of the object
print(ApiV1AlertsRulesRuleIdDeleteRequest.to_json())

# convert the object into a dict
api_v1_alerts_rules_rule_id_delete_request_dict = api_v1_alerts_rules_rule_id_delete_request_instance.to_dict()
# create an instance of ApiV1AlertsRulesRuleIdDeleteRequest from a dict
api_v1_alerts_rules_rule_id_delete_request_from_dict = ApiV1AlertsRulesRuleIdDeleteRequest.from_dict(api_v1_alerts_rules_rule_id_delete_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


s the OwnerAddress field if non-nil, zero value otherwise.

### GetOwnerAddressOk

`func (o *ApiV1AlertsRulesRuleIdDeleteRequest) GetOwnerAddressOk() (*string, bool)`

GetOwnerAddressOk returns a tuple with the OwnerAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwnerAddress

`func (o *ApiV1AlertsRulesRuleIdDeleteRequest) SetOwnerAddress(v string)`

SetOwnerAddress sets OwnerAddress field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


