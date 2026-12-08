# Amazon Bedrock: publish each model's facts beside its foundation-model listing

- Upstream spec: Bedrock API reference https://docs.aws.amazon.com/bedrock/latest/APIReference/
  (`ListFoundationModels`/`GetFoundationModel` carry each model's capabilities;
  inference via InvokeModel/Converse); samples `aws-samples/amazon-bedrock-samples`.
- Deliverables: `client/check.ts` (reference client, bun/node) and `server/`
  (a listing item whose `describedby` carries a model-layer facts document in
  the published shape, contract H4; fixture limits are illustrative, model id
  follows the AWS docs' own InvokeModel example).
- Integration point (host side): the model listing response a client already
  reads (ListFoundationModels output or an OpenAI-compatible listing behind
  bedrock-runtime) — one descriptor per item from the route's own facts
  (H1-H5); client precedence is C4.
- Verification: `bun client/check.ts server/listing.json amazon.titan-text-express-v1`
  prints `{"model":"amazon.titan-text-express-v1","layer":"model","context":131072,"output":4096}`
  with digest and size verified.
