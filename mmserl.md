### upload
1. get upload token
    - new file upload
        + request
        ```xml
        <iq type="get" id="2115763">
            <query xmlns="aft:mms" query_type="upload" type="1" multipart="1"></query>
        </iq>
        ```
        + response          
        ```xml
        <iq from='alice@localhost' to='alice@localhost' id='2115763' type='result'>
            <query xmlns='aft:mms' query_type='upload' type="1" multipart="1">
                <token>3e4963702884b4ddf72a696c81ee49b</token>
                <file>1c7ca8f4-8e79-4e0a-8672-64b831da9a36</file>
                <expiration>1428994820549535</expiration>
                <uploadid>ADKDLLSUO12KKK</uploadid> <!-- for multipart upload -->
            </query>
        </iq>
        ```
    - extend the expiration
        + request

        ```xml
        <iq type="get" id="2115763">
            <query xmlns="aft:mms" query_type="upload">
                <file>1c7ca8f4-8e79-4e0a-8672-64b831da9a36</file>
            </query>
        </iq>
        ```
        + response

        ```xml
        <iq from='alice@localhost' to='bob@localhost/1' id='2115763' type='result'>
            <query xmlns='aft:mms' query_type='upload'>
                <token>3e4963702884b4ddf72a696c81ee49b</token>
                <file>1c7ca8f4-8e79-4e0a-8672-64b831da9a36</file>
                <expiration>1428994820549535</expiration>
            </query>
        </iq>
        ```
2.  upload to mms
    - method<br/>
        http post, multipart/form-data
    + url<br/>
                http://server-ip:8080/upload

    + headers

        ```python
        headers = {
                'fileid': '1c7ca8f4-8e79-4e0a-8672-64b831da9a36', # file id
                'filesize': 600, # file size
                'type': 1, # file type, 1: avatar, 2: message, 3. project                   
                'filename': 'test1.txt', # file name
                'owner': 'alice@localhost', # file owner
                'token': '3e4963702884b4ddf72a696c81ee49b',  # token    
                'expiration': 1428994820549535, # token expiration
                'mimetype': 'image/jpeg' # mime type, default: application/octet-stream
                'uploadid': 'ASFSSDSDSDSD12SDDS', # uploadid, only for multipart upload
                'partNumber': 1 , # part number, only for multipart upload, must be an integer between 1 and 10000
            }
        ```

    + content<br/>
        file content

    + response

        ```json
        {
            "fileid": "abcdefg123",
            "code": 10002,
            "multipart": "1",
            "partNumber": "1",
            "etag": "adfasdfadsfasdf"  
        }
        ```

        - status:
            + 200: ok
            + 400: something wrong
        - code:
            + success
                - 10001: file uploaded
                - 10002: file chunk uploaded
            + error
                + 10010: header params error
                + 10011: upload error
                + 10012: save to database error
                + 10013: dulicate partNumber
                + 10014: multipart upload error
                + 10015: multipart upload not exists or expired
        
3. complete multipart upload
    - request

    ```xml
     <iq type="set" id="2115763">
        <query xmlns="aft:mms" query_type="complete">
            <file>30a48fb596b447b485fb813bc813bea2</file>
            <uploadid>9904501901A745D2B76A49AA8BE1A496</uploadid>
        </query>
    </iq>
    ```
    - response

    ```xml
     <iq type="result" id="2115763">
        <query xmlns="aft:mms" query_type="complete">
            <file>30a48fb596b447b485fb813bc813bea2</file>
            <uploadid>9904501901A745D2B76A49AA8BE1A496</uploadid>
        </query>
    </iq>
    ```
### download
- get url
    - request
    
        ```xml
        <iq type="get" id="2115763">
                <query xmlns="aft:mms" query_type="download">
                    <file>1c7ca8f4-8e79-4e0a-8672-64b831da9a36</file>
                </query>
        </iq>
        ```
    
    - respone

        ```xml
        <iq type="result" id="2115763">
            <query xmlns="aft:mms" query_type="download" >https://xxx.aft.s3.amazonaws.com/8e13373a-46e8-40c4-8f18-dc2c9cf21223?AWSAccessKeyId=AKIAIQJNLH5YIBB3LV4Q&amp;Signature=yXTcTAfMstsIQzN5Opx5xGM9ur8%3D&amp;Expires=1426237616</query>
        </iq>
    ```

### MongooseIM error code
    + 19001: file id required
    + 19002: project library file
    + 19003: get link for oss failed
    + 19004: file id not exists or not uploaded
    + 19005: redis set error
    + 19006: id not exists or expired
    + 19007: multipart init failed
    + 19008: fileid not valid
    + 19009: uploadid not valid
    + 19010: uploadid not exists or expired
    + 19011: no uploaded parts
    + 19012: oss multipart complete error
    + 19013: save to database error