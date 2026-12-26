# orvey MCP tools, field by field

The server's own descriptions are authoritative (`tools/list`); this is the short map.

## Orient

- `get_studio_info` `topic`: `instructions` (workflows; `name` to read one, `path` for its files), `model_instructions`
  (`model` id or the default), `models` (the ones on offer, with `max_references` each), `account` (the person's token balance, recent spending, what a picture
  costs per model and resolution), `frameworks`, `presets`, `learnings` (`q`), `prompting_guide`.
- `list_folders`, `create_folder` (`name`, `parent`): results go to `MCP / <program> / <task>` unless `folder` is given.

## Make

- `create_images`: `prompt` (the person's own words, any language), `aspect`, `count`, `refs` (image ids, `ast_` ids,
  data URLs or https links; the prompt calls them image 1, image 2), `ref_files`, `folder`, `name`, `wait`, `dry_run`,
  `idempotency_key`; `background: "transparent"` for the subject alone on real transparency (any model). Leave `model`, `purpose`, `tier`, `quality` out unless the person asked; a model the person named
  goes with `person_named_model: true`.
- `edit_image`: `image_id` (or `file`) + `change` in the person's words; `count` 1-4, `keep_faces`. `action`:
  `upscale` (4K, details kept), `remove_background` (the subject on a transparent PNG; costs as one edit), `expand` (continue the picture to a new `aspect`),
  only when the person asks for that; `change` then adds their own words.
- `create_concepts`: `brief`, `shared` (`refs`, `aspect` ...), `ideate` (`n`, default 4; `vary`: `idea` or `style`) or your
  own `concepts`; `ref_files`, `diversity`, `per_concept`, `dry_run`, `wait`, `name`.
- `create_storyboard`: `script`, `refs` or `ref_files` with `ref_names`, `seconds`, `aspect`, `look`, `genre`, `example`, `tier`,
  `dry_run`; with `id`: that storyboard (`redo`, or `rev` + `shots` to change it).
- `run_experiment`: `base` request + one `vary` axis (`axis`, `values`); `per_variant` 2-3; read it with `wait_for_batch` (its `e_` id), then `record_verdict`.
- `upload_reference`: `data` (base64), `url` (https), or `file`; with none of them an `upload_url` for
  `curl -sS -T shot.png '<upload_url>'`. Returns an `ast_` id.
- `run_graph`: canvases the person built in the studio; `dry_run` first.

## Look and decide

- `wait_for_batch`: `batch_id` (a batch, concepts, a storyboard `sb_`, an experiment `e_`), `until` (`done` or `picked`), `timeout`.
- `view_images`: up to 6 `ids`, or `batch_id` with `picked: true` or `keys`; `size` 512-1568.
- `search_images`: `q`, `semantic`, `similar_to`, `folder`, `tag`, `favorite`, `min_rating`, `batch`, `limit`.
- `analyze_image`: `kind` `palette`, `compare` (with `candidate`), `describe`, `critique`, `caption`.
- `annotate_image`: `rating` 1-5, `note`, `tags`, `favorite`, `folder`.

## Prompts

- `enhance_prompt` only when the person asks: `prompt`, `refs` (it looks at them), `before` (summaries of earlier
  proposals). The free lint is part of `create_images` `dry_run`.

## The studio view

- `open_studio` (`batch_id` optional) opens the full-screen studio. The view itself uses `studio_refresh` and
  `select_concepts`, which are for the page, not for you.
