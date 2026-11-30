# ApiV1MetadataAssetIdLogoPatchRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**logo_url** | **str** |  | 
**updated_by** | **str** |  | 

## Example

```python
from bridge_watch_client.models.api_v1_metadata_asset_id_logo_patch_request import ApiV1MetadataAssetIdLogoPatchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ApiV1MetadataAssetIdLogoPatchRequest from a JSON string
api_v1_metadata_asset_id_logo_patch_request_instance = ApiV1MetadataAssetIdLogoPatchRequest.from_json(json)
# print the JSON string representation of the object
print(ApiV1MetadataAssetIdLogoPatchRequest.to_json())

# convert the object into a dict
api_v1_metadata_asset_id_logo_patch_request_dict = api_v1_metadata_asset_id_logo_patch_request_instance.to_dict()
# create an instance of ApiV1MetadataAssetIdLogoPatchRequest from a dict
api_v1_metadata_asset_id_logo_patch_request_from_dict = ApiV1MetadataAssetIdLogoPatchRequest.from_dict(api_v1_metadata_asset_id_logo_patch_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


 the LogoUrl field if non-nil, zero value otherwise.

### GetLogoUrlOk

`func (o *ApiV1MetadataAssetIdLogoPatchRequest) GetLogoUrlOk() (*string, bool)`

GetLogoUrlOk returns a tuple with the LogoUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogoUrl

`func (o *ApiV1MetadataAssetIdLogoPatchRequest) SetLogoUrl(v string)`

SetLogoUrl sets LogoUrl field to given value.


### GetUpdatedBy

`func (o *ApiV1MetadataAssetIdLogoPatchRequest) GetUpdatedBy() string`

GetUpdatedBy returns the UpdatedBy field if non-nil, zero value otherwise.

### GetUpdatedByOk

`func (o *ApiV1MetadataAssetIdLogoPatchRequest) GetUpdatedByOk() (*string, bool)`

GetUpdatedByOk returns a tuple with the UpdatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedBy

`func (o *ApiV1MetadataAssetIdLogoPatchRequest) SetUpdatedBy(v string)`

SetUpdatedBy sets UpdatedBy field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


