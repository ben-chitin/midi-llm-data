# Data format (pilot v0)

Each UTF-8 line in `data/parameters.jsonl` is a JSON object describing one extracted parameter mapping. Keys: `id` (stable unique string), `device_id`, `manufacturer`, `model`, `product_type` (`hardware` or `plugin`), `parameter`, `protocol` (`cc` or `nrpn`), `number` (integer), `min` and `max` (inclusive integer MIDI values, not panel display units), `direction` (`receive`, `transmit`, or `both` relative to the device), `source_url`, `source_title`, `source_version`, `source_sha256`, `retrieved_at` (ISO date), `source_page`, `page_kind` (`printed` or `pdf`), `review_state` (currently `extracted`), and `firmware` (string or null if unknown).

A record is an extracted candidate, not an authorization to send a message. Current records describe global settings; changing them may have side effects. This pilot does not yet represent SysEx, plugin automation, value labels, firmware ranges or review evidence. Missing fields or missing records must not be interpreted as evidence of unsupported behavior.

Source for initial records: OB-6 Operation Manual v1.2, printed page 83 (PDF page 93), SHA-256 `9437d7565be6ff84b914a4e9ae6ace91aef502559c61694c890b281ba0d21f0f`. The source document remains the property of its respective rights holder and is not distributed here.
