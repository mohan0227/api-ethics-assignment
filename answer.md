******************************************************
TASK 1
******************************************************
-----------------------------------------------------------------------
S.No        Fields              PII             Drop/mask/pseudonymize
-----------------------------------------------------------------------
1.          full_name           Direct          Drop
2.          email               Direct          Drop
3.          date_of_birth       Indirect        Mask
4.          zip_code            Indirect        Mask
5.          job_title           Indirect        Mask
6.          diagnosis_notes     Indirect        Hash

-> The direct PII's can be remove from the dataframe. The email should definitely be dropped since it is unique identifier and can be used to pinpoint the individual exactly.

-> The indirect PII's can be masked by removing part of the text or replacing it with range of values. The diagnosis notes may be an indirect PII yet it can contain informations like full name, email address, etc. So using NLP, those fields can be hashed or redacted to avoid harm.

******************************************************
TASK 2
******************************************************

The given code doesn't check for any personal identifiable information. The result could contain sensistive information for example name and email address which could result in direct harm and there are no rate limits.

'''
import requests
import pandas as pd
import time

API_URL = "https://healthstats-api.example.com/records"
API_KEY = "free_tier_key_abc123"

records = []
for page in range(1, 101):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    data = response.json()
    time.sleep(1)

    df = pd.DataFrame(data)
    pii_fields = ["full_name", "email", "date_of_birth", "zip_code", "job_title", "diagnosis_notes"]

    flag = []
    for col in df.columns:
        for field in pii_fields:
            if field in col.lower():
                flag.append(field)

    direct_pii = ["full_name", "email"]
    indirect_pii = ["date_of_birth", "zip_code", "job_title"]

    for col in flag:
        if col in direct_pii:
            df.drop(columns=[col], inplace=True)
        if col in indirect_pii:
            df[col] = '***REDACTED***'

    new_data = df.to_json()
    records.extend(new)

# Store all records permanently in company database
save_to_database(records)
'''