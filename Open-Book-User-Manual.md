## Adding Books

Books can only be `.txt` format. `TODO: Add header and formatting details.`

New books can be freely placed in the created `/BOOKS` directory, or in the root of the SD Card where they will be moved to `/BOOKS` when processed.

## My Library

| **Button** | **Action** |
| ---------- | --- |
| Down       | Highlight the next listed book |
| Up         | Highlight the previous listed book |
| Right      | Open the details and description of the highlighted book |
| Left       | Open the details and description of the highlighted book |
| Center     | Open the highlighted book |
| Page Left  | Open the next page of books (Only available if you have more than 12 books) |
| Page Right | Open the previous page of books (Only available if you have more than 12 books) |

## Book Reader

| **Button** | **Action** |
| ---------- | --- |
| Down       | NOT USED |
| Up         | Open fast pagination |
| Right      | NOT USED |
| Left       | NOT USED |
| Center     | Return to My Library |
| Page Left  | Navigate to the next page |
| Page Right | Navigate to the previous page |

## Configuration Options

The file `/_OPENBOOK/openbook.conf` currently supports the following options:

| **key** | **value** |
| --- | --- |
| `I18N.TAG` | Changes the current language for the OpenBook, a two-character ISO 639-1 language tag, ie `en`. Defaults to English if the key is not present or the language is missing or misconfigured. |
| `LOG.DEBUG` | `1` enables debug level logging. This will slow down many process as writing to the SD is costly. |
| `LOG.TRUNCATE` | `1` enables log file truncating, this will clear the log file and start a new one on every boot. |

