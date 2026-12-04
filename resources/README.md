# Practice resources

All data is fictional and provided for offline paper or software-editor exercises. The coordinate data contains XYZ only; no orientation, robot configuration, reachability, collision or payload validation is implied. I/O is informational and simulated only, not safety-related. No controller deployment.

| File | Purpose |
|---|---|
| [positions.csv](./positions.csv) | XYZ geometry (5 + 12 = 17 mm) |
| [recipes.csv](./recipes.csv) | Three recipes (1, 2, 5) |
| [recipe_points.csv](./recipe_points.csv) | Symbolic recipe-point references |
| [offsets.csv](./offsets.csv) | Two accepted and one deliberately invalid offset |
| [frame_catalog.csv](./frame_catalog.csv) | Unverified symbolic frame/tool names |
| [path_review.csv](./path_review.csv) | One deliberately invalid frame reference |
| [io_map.csv](./io_map.csv) | Paper I/O interface |
| [handshake_trace.csv](./handshake_trace.csv) | Six rows; two request edges and one contradictory status |
| [alarms.csv](./alarms.csv) | Fictional diagnostic codes |
| [production.csv](./production.csv) | Six records; 450 parts, 13 defects, 437 good |
| [test_record.csv](./test_record.csv) | Test evidence template |
| [source_example.txt](./source_example.txt) | Platform-specific source reading exercise |
| [native_examples/VAL3_program_body.txt](./native_examples/VAL3_program_body.txt) | Illustrative source sketch; not controller-validated |

Use a text editor, spreadsheet or manual table to replay inputs; native CSV import is not assumed. Preserve original fixtures.
