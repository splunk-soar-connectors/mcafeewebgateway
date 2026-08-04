# McAfee Web Gateway

Publisher: Splunk Community <br>
Connector Version: 2.0.1 <br>
Product Vendor: McAfee <br>
Product Name: McAfee Web Gateway <br>
Minimum Product Version: 4.9.39220

This app integrates with McAfee Web Gateway to perform contain and correct actions for maintaining lists

### Configuration variables

This table lists the configuration variables required to operate McAfee Web Gateway. These variables are specified when configuring a McAfee Web Gateway asset in Splunk SOAR.

VARIABLE | REQUIRED | TYPE | DESCRIPTION
-------- | -------- | ---- | -----------
**base_url** | required | string | Base URL [Use port 4712 for https and 4711 for http] |
**verify_server_cert** | optional | boolean | Verify SSL |
**username** | required | string | Username |
**password** | required | password | Password |

### Supported Actions

[test connectivity](#action-test-connectivity) - Validate the asset configuration for connectivity using supplied configuration <br>
[block url](#action-block-url) - Add URL to a list <br>
[unblock url](#action-unblock-url) - Remove URL from a list <br>
[block ip](#action-block-ip) - Add IP to a list <br>
[unblock ip](#action-unblock-ip) - Remove IP from a list <br>
[block domain](#action-block-domain) - Add domain to a list <br>
[unblock domain](#action-unblock-domain) - Remove a domain from a list <br>
[add entry](#action-add-entry) - Add an entry to a list <br>
[remove entry](#action-remove-entry) - Remove an entry from a list <br>
[list lists](#action-list-lists) - Returns the available lists <br>
[get list](#action-get-list) - Returns contents of a list

## action: 'test connectivity'

Validate the asset configuration for connectivity using supplied configuration

Type: **test** <br>
Read only: **True**

#### Action Parameters

No parameters are required for this action

#### Action Output

No Output

## action: 'block url'

Add URL to a list

Type: **contain** <br>
Read only: **False**

Either 'list_title' or 'list_id' are required, but the 'list_id' is faster and recommended (if available). <br> Note: Only adds URL to a list and blocking only occurs if the list is added to a rule on McAfee Web Gateway.

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**url** | required | URL to block | string | `url` |
**description** | optional | Description to add to the entry | string | |
**list_title** | optional | List Title (either 'list_title' or 'list_id' are required) | string | `mcafee web gateway list title` |
**list_id** | optional | List ID (either 'list_title' or 'list_id' are required) | string | `mcafee web gateway list id` |
**entry_position** | optional | Position of the list to add the block entry | numeric | `mcafee web gateway entry position` |
**complex** | optional | Complex entry, to include a category and specify a protocol | boolean | |
**category** | optional | Category (complex entry only) | string | |
**protocol** | optional | Protocol (complex entry only) | string | |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.category | string | | |
action_result.parameter.complex | boolean | | False True |
action_result.parameter.description | string | | Added by Splunk> Phantom |
action_result.parameter.entry_position | numeric | `mcafee web gateway entry position` | |
action_result.parameter.list_id | string | `mcafee web gateway list id` | com.scur.type.string.261 |
action_result.parameter.list_title | string | `mcafee web gateway list title` | |
action_result.parameter.protocol | string | | any |
action_result.parameter.url | string | `url` | https://fakeurl.com/fake2 |
action_result.data.\*.entry.content.listEntry.entry | string | `url` | https://fakeurl.com/fake2 |
action_result.data.\*.entry.content.listEntry.description | string | | Added by Splunk> Phantom |
action_result.data.\*.entry.id | string | `mcafee web gateway entry position` | 0 |
action_result.data.\*.entry.title | string | | List entry at position 0 |
action_result.status | string | | success failed |
action_result.message | string | | Successfully added url to list |
action_result.summary | string | | |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'unblock url'

Remove URL from a list

Type: **correct** <br>
Read only: **False**

Either 'entry_position' or 'url' is required, but the 'entry_position' is faster and recommended (if available). <br> Note: Only removes URL from a list and unblocking only occurs if the list is assigned to a rule on McAfee Web Gateway.

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**url** | optional | URL to unblock (either 'url' or 'entry_position' are required) | string | `url` |
**entry_position** | optional | Position of the list entry to remove from the list | numeric | `mcafee web gateway entry position` |
**list_title** | optional | List Title (either 'list_title' or 'list_id' are required) | string | `mcafee web gateway list title` |
**list_id** | optional | List ID (either 'list_title' or 'list_id' are required) | string | `mcafee web gateway list id` |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.entry_position | numeric | `mcafee web gateway entry position` | 1 |
action_result.parameter.list_id | string | `mcafee web gateway list id` | com.scur.type.string.261 |
action_result.parameter.list_title | string | `mcafee web gateway list title` | |
action_result.parameter.url | string | `url` | |
action_result.data.\*.entry.content.listEntry.entry | string | `url` | https://fakeurl.com/fake4 |
action_result.data.\*.entry.content.listEntry.description | string | | Added by Splunk> Phantom |
action_result.data.\*.entry.id | string | `mcafee web gateway entry position` | 1 |
action_result.data.\*.entry.title | string | | List entry at position 1 |
action_result.status | string | | success failed |
action_result.message | string | | Successfully removed url from list |
action_result.summary | string | | |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'block ip'

Add IP to a list

Type: **contain** <br>
Read only: **False**

Either 'list_title' or 'list_id' is required, but the 'list_id' is faster and recommended (if available). <br> Note: Only adds IP to a list and blocking only occurs if the list is added to a rule on McAfee Web Gateway.

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**ip** | required | IP to block | string | `ip` |
**description** | optional | Description to add to the entry | string | |
**list_title** | optional | List Title (either 'list_title' or 'list_id' are required) | string | `mcafee web gateway list title` |
**list_id** | optional | List ID (either 'list_title' or 'list_id' are required) | string | `mcafee web gateway list id` |
**entry_position** | optional | Position of the list to add the block entry | numeric | `mcafee web gateway entry position` |
**complex** | optional | Complex entry, to include a category and specify a protocol | boolean | |
**category** | optional | Category (complex entry only) | string | |
**protocol** | optional | Protocol (complex entry only) | string | |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.category | string | | |
action_result.parameter.complex | boolean | | False True |
action_result.parameter.description | string | | Added by Splunk> Phantom |
action_result.parameter.entry_position | numeric | `mcafee web gateway entry position` | |
action_result.parameter.list_id | string | `mcafee web gateway list id` | com.scur.type.string.261 |
action_result.parameter.list_title | string | `mcafee web gateway list title` | |
action_result.parameter.protocol | string | | any |
action_result.parameter.ip | string | `ip` | 192.0.2.1 |
action_result.data.\*.entry.content.listEntry.entry | string | `ip` | 192.0.2.1 |
action_result.data.\*.entry.content.listEntry.description | string | | Added by Splunk> Phantom |
action_result.data.\*.entry.id | string | `mcafee web gateway entry position` | 0 |
action_result.data.\*.entry.title | string | | List entry at position 0 |
action_result.status | string | | success failed |
action_result.message | string | | Successfully added ip to list |
action_result.summary | string | | |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'unblock ip'

Remove IP from a list

Type: **correct** <br>
Read only: **False**

Either 'entry_position' or 'ip' is required, but the 'entry_position' is faster and recommended (if available). <br> Note: Only removes IP from a list and unblocking only occurs if the list is assigned to a rule on McAfee Web Gateway.

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**ip** | optional | IP to unblock (either 'ip' or 'entry_position' are required) | string | `ip` |
**entry_position** | optional | Position of the list entry to remove from the list | numeric | `mcafee web gateway entry position` |
**list_title** | optional | List Title (either 'list_title' or 'list_id' are required) | string | `mcafee web gateway list title` |
**list_id** | optional | List ID (either 'list_title' or 'list_id' are required) | string | `mcafee web gateway list id` |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.entry_position | numeric | `mcafee web gateway entry position` | 1 |
action_result.parameter.list_id | string | `mcafee web gateway list id` | com.scur.type.string.261 |
action_result.parameter.list_title | string | `mcafee web gateway list title` | |
action_result.parameter.ip | string | `ip` | |
action_result.data.\*.entry.content.listEntry.entry | string | `ip` | 192.0.2.1 |
action_result.data.\*.entry.content.listEntry.description | string | | Added by Splunk> Phantom |
action_result.data.\*.entry.id | string | `mcafee web gateway entry position` | 1 |
action_result.data.\*.entry.title | string | | List entry at position 1 |
action_result.status | string | | success failed |
action_result.message | string | | Successfully removed ip from list |
action_result.summary | string | | |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'block domain'

Add domain to a list

Type: **contain** <br>
Read only: **False**

Either 'list_title' or 'list_id' is required, but the 'list_id' is faster and recommended (if available). <br> Note: Only adds domain to a list and blocking only occurs if the list is added to a rule on McAfee Web Gateway.

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**domain** | required | Domain to block | string | `domain` |
**description** | optional | Description to add to the entry | string | |
**list_title** | optional | List Title (either 'list_title' or 'list_id' are required) | string | `mcafee web gateway list title` |
**list_id** | optional | List ID (either 'list_title' or 'list_id' are required) | string | `mcafee web gateway list id` |
**entry_position** | optional | Position of the list to add the block entry | numeric | `mcafee web gateway entry position` |
**complex** | optional | Complex entry, to include a category and specify a protocol | boolean | |
**category** | optional | Category (complex entry only) | string | |
**protocol** | optional | Protocol (complex entry only) | string | |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.category | string | | |
action_result.parameter.complex | boolean | | False True |
action_result.parameter.description | string | | Added by Splunk> Phantom |
action_result.parameter.entry_position | numeric | `mcafee web gateway entry position` | |
action_result.parameter.list_id | string | `mcafee web gateway list id` | com.scur.type.string.261 |
action_result.parameter.list_title | string | `mcafee web gateway list title` | |
action_result.parameter.protocol | string | | any |
action_result.parameter.domain | string | `domain` | fakedomain.com |
action_result.data.\*.entry.content.listEntry.entry | string | `domain` | fakedomain.com |
action_result.data.\*.entry.content.listEntry.description | string | | Added by Splunk> Phantom |
action_result.data.\*.entry.id | string | `mcafee web gateway entry position` | 0 |
action_result.data.\*.entry.title | string | | List entry at position 0 |
action_result.status | string | | success failed |
action_result.message | string | | Successfully added domain to list |
action_result.summary | string | | |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'unblock domain'

Remove a domain from a list

Type: **correct** <br>
Read only: **False**

Either 'entry_position' or 'domain' is required, but the 'entry_position' is faster and recommended (if available). <br> Note: Only removes domain from a list and unblocking only occurs if the list is assigned to a rule on McAfee Web Gateway.

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**domain** | optional | Domain to unblock (either 'domain' or 'entry_position' are required) | string | `domain` |
**entry_position** | optional | Position of the list entry to remove from the list | numeric | `mcafee web gateway entry position` |
**list_title** | optional | List Title (either 'list_title' or 'list_id' are required) | string | `mcafee web gateway list title` |
**list_id** | optional | List ID (either 'list_title' or 'list_id' are required) | string | `mcafee web gateway list id` |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.entry_position | numeric | `mcafee web gateway entry position` | 1 |
action_result.parameter.list_id | string | `mcafee web gateway list id` | com.scur.type.string.261 |
action_result.parameter.list_title | string | `mcafee web gateway list title` | |
action_result.parameter.domain | string | `domain` | |
action_result.data.\*.entry.content.listEntry.entry | string | `domain` | fakedomain.com |
action_result.data.\*.entry.content.listEntry.description | string | | Added by Splunk> Phantom |
action_result.data.\*.entry.id | string | `mcafee web gateway entry position` | 1 |
action_result.data.\*.entry.title | string | | List entry at position 1 |
action_result.status | string | | success failed |
action_result.message | string | | Successfully removed domain from list. |
action_result.summary | string | | |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'add entry'

Add an entry to a list

Type: **contain** <br>
Read only: **False**

Either 'list_title' or 'list_id' is required, but the list_id is faster and recommended (if available). <br> Note: Only adds an entry to a list and blocking only occurs if the list is added to a rule on McAfee Web Gateway.

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**entry** | required | Entry to add | string | `url` `domain` `ip` `ip range` |
**description** | optional | Description to add to the entry | string | |
**list_title** | optional | List Title (either 'list_title' or 'list_id' are required) | string | `mcafee web gateway list title` |
**list_id** | optional | List ID (either 'list_title' or 'list_id' are required) | string | `mcafee web gateway list id` |
**entry_position** | optional | Position of the list to add the block entry | numeric | `mcafee web gateway entry position` |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.description | string | | Added by Splunk> Phantom |
action_result.parameter.entry_position | numeric | `mcafee web gateway entry position` | |
action_result.parameter.list_id | string | `mcafee web gateway list id` | com.scur.type.string.261 |
action_result.parameter.list_title | string | `mcafee web gateway list title` | |
action_result.parameter.entry | string | `url` `domain` `ip` `ip range` | https://my.test.us/ example.com 10.0.0.0 |
action_result.data.\*.entry.content.listEntry.entry | string | `url` `domain` `ip` `ip range` | https://my.test.us/ example.com 10.0.0.0 |
action_result.data.\*.entry.content.listEntry.description | string | | Added by Splunk> Phantom |
action_result.data.\*.entry.id | string | `mcafee web gateway entry position` | 0 |
action_result.data.\*.entry.title | string | | List entry at position 0 |
action_result.status | string | | success failed |
action_result.message | string | | Successfully added item to list |
action_result.summary | string | | |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'remove entry'

Remove an entry from a list

Type: **correct** <br>
Read only: **False**

Either 'entry_position' or item are required, but the 'entry_position' is faster and recommended (if available). <br> Note: Only removes an entry from a list and unblocking only occurs if the list is assigned to a rule on McAfee Web Gateway.

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**entry** | optional | Entry to remove (either 'entry' or 'entry_position' are required) | string | `url` `domain` `ip` `ip range` |
**entry_position** | optional | Position of the list entry to remove from the list | numeric | `mcafee web gateway entry position` |
**list_title** | optional | List Title (either 'list_title' or 'list_id' are required) | string | `mcafee web gateway list title` |
**list_id** | optional | List ID (either 'list_title' or 'list_id' are required) | string | `mcafee web gateway list id` |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.entry_position | numeric | `mcafee web gateway entry position` | 1 |
action_result.parameter.list_id | string | `mcafee web gateway list id` | com.scur.type.string.261 |
action_result.parameter.list_title | string | `mcafee web gateway list title` | |
action_result.parameter.entry | string | `url` `domain` `ip` `ip range` | |
action_result.data.\*.entry.content.listEntry.entry | string | `url` `domain` `ip` `ip range` | https://my.test.us/ example.com 10.0.0.0 |
action_result.data.\*.entry.content.listEntry.description | string | | Added by Splunk> Phantom |
action_result.data.\*.entry.id | string | `mcafee web gateway entry position` | 1 |
action_result.data.\*.entry.title | string | | List entry at position 1 |
action_result.status | string | | success failed |
action_result.message | string | | Successfully removed item from list. |
action_result.summary | string | | |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'list lists'

Returns the available lists

Type: **investigate** <br>
Read only: **True**

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**type** | optional | List Type | string | |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.type | string | | any |
action_result.data.\*.id | string | `mcafee web gateway list id` | com.scur.list.applcntrl.data_analytics |
action_result.data.\*.title | string | `mcafee web gateway list title` | Data Analytics |
action_result.data.\*.listType | string | | applcontrol |
action_result.status | string | | success failed |
action_result.message | string | | Successfully returned lists |
action_result.summary | string | | |
action_result.summary.lists_found | numeric | | 198 |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'get list'

Returns contents of a list

Type: **investigate** <br>
Read only: **True**

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**list_title** | optional | List Title | string | `mcafee web gateway list title` |
**list_id** | optional | List ID | string | `mcafee web gateway list id` |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.list_id | string | `mcafee web gateway list id` | com.scur.type.string.893 |
action_result.parameter.list_title | string | `mcafee web gateway list title` | Test Blocks |
action_result.data.\*.description | string | | |
action_result.data.\*.entry_position | numeric | `mcafee web gateway entry position` | |
action_result.data.\*.entry | string | `url` `domain` `ip` `ip range` | https://my.test.us/ example.com 10.0.0.0 |
action_result.status | string | | success failed |
action_result.message | string | | Successfully returned list |
action_result.summary.classifier | string | | Other |
action_result.summary.defaultRights | string | | 2 |
action_result.summary.description | string | | |
action_result.summary.id | string | `mcafee web gateway list id` | com.scur.type.string.893 |
action_result.summary.list_entries | numeric | | 2 |
action_result.summary.mwg-version | string | | 7.8.2.12.0-29703 |
action_result.summary.name | string | `mcafee web gateway list title` | Test Blocks |
action_result.summary.structuralList | string | | false |
action_result.summary.systemList | string | | false |
action_result.summary.typeId | string | | com.scur.type.string |
action_result.summary.version | string | | 1.0.3.46 |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

______________________________________________________________________

Auto-generated Splunk SOAR Connector documentation.

Copyright 2026 Splunk Inc.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing,
software distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and limitations under the License.
