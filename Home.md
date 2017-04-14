# cmr config file template


``````[credentials]`````` <br>
``````provider = *****`````` <br>
``````username = ******``````<br>
``````password = ******``````<br>
``````client_id = ******``````<br>
``````echo_token = ******``````<br>

************# Please note cmr_host and request_token_url links point to test environment.************

``````[request]``````<br>
``````request_token_url = https://api-test.echo.nasa.gov/echo-rest/tokens/ ``````<br>
``````content_type = application/echo10+xml``````<br>
``````cmr_host = cmr.uat.earthdata.nasa.gov ``````<br>
``````ingest_url = https://%(cmr_host)s/ingest/providers/``````<br>
``````page_size = 50``````<br>
``````search_granule_url = https://%(cmr_host)s/search/granules``````<br>
``````search_collection_url = https://%(cmr_host)s/search/collections``````<br>


# This scetion is to generate xml metadata from a databse using reast api to ingest to cmr
``````[metadata]``````<br>
``````metadata_api_url = ``````<br>
``````metadata_api_key = ``````<br>

``````[restapi]``````<br>
``````REST_HOST_URL = ************************/``````<br>
``````WR_API_KEY = ********************************``````<br>
``````DATABASENAME = *************``````<br>
``````SCHEMA = ********``````<br>

