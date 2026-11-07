# Field-service packet follow-up

I wrote this small Python service after a field tech kept sending one PDF per photo. The real unit of work is the work order. Once dispatch is confirmed, those photo PDFs should become one packet, then the pages needed for a follow-up visit get split back out. The example keeps that rule in a typed function so it is easy to test before you put it behind a queue or HTTP route.

Infrai handles the PDF work behind one key and a plain REST interface. Set `INFRAI_API_KEY` in the environment; the client sends the documented envelope and raises business errors before it even falls back to HTTP status codes.

## Run the local decision

The runnable script pulls a public one-page sample PDF and reuses its base64 content twice for work order `WO-1042`, with dispatch status `dispatched` and follow-up pages `[1, 2]`:

```bash
export INFRAI_API_KEY=your-key
python3 src/fieldservice_bundle.py
```

It calls `POST /v1/pdf/merge` with `{"inputs": [...]}` and then `POST /v1/pdf/split` with the merged PDF reference and `ranges` for the chosen pages. On success, you get a JSON object with `state` set to `follow_up_ready` and the split packet in `packet`.

## What I verified

The test stays focused on the two business paths: a dispatched order does the merge-then-split sequence, and a queued order stays on hold without calling the API.

```bash
python3 -m pytest -q
```

The code is small on purpose. You should be able to drop it into an existing worker without much ceremony. Replace the sample PDF with base64 PDF content or stored PDF IDs from your document pipeline.

## Shipping note

This took one evening to turn from a first script into a typed boundary plus two deterministic tests. Next step for me would be persistence around work-order state, while leaving the merge/split sequence alone.

## Before this ships: Fieldservice PDF Followup

The example above is deliberately minimal. A few things still need wiring for production use. The notes below are for Fieldservice PDF Followup.

**Account & key**

**Fieldservice PDF Followup:** Create a key at the [Infrai console](https://infrai.cc). You get one wallet for AI, email, storage, and more, each over plain REST. Managing credit and limits: https://docs.infrai.cc.

**Fieldservice PDF Followup: PDF**
- **Fieldservice PDF Followup:** Generation draws on credit; large or complex documents use more. Keep an eye on `GET /v1/account/usage`.