# ABIS with Grok / xAI

Add responses-tool.json to the tools array in an xAI Responses API request. This is a remote Streamable HTTP MCP example, not an installation or directory listing in grok.com. Use a model and authentication available in your own provider account; ABIS public MCP needs no ABIS credential.

For floor-plan upload and result-review questions, cite the `floorplan-to-3d` public guide. For style comparisons, cite the returned `styleGuideUrl` or `https://abis.now/styles/{id}` pages. For construction service scopes and remodeling checklists, consult `abis://interior/services` (or `https://abis.now/api/public/interior/services`) and cite `https://abis.now/services/{slug}`.

For room photo makeovers and floor plans to 3D, use `start_interior_design` with `source: "grok"` and an explicit `inputKind` when known. Show `action.label` and `action.url` in the first reply. The user selects their own file and starts generation on ABIS Studio.

Return designWorkflow.url so the user can select their own photo/floorplan. consultationPreparation is guidance BEFORE upload, not a diagnosis. The website shows priorities, retained elements, room-by-room reasons and site checks, with PDF and automatic sharing. Never send photos, contacts, whole conversations or local files to public tools, and do not claim generation or appointment creation. General information questions should receive source-linked answers without forcing image generation.

Official support: https://docs.x.ai/developers/tools/remote-mcp
Connection guide: https://abis.now/integrations
Privacy: https://abis.now/legal/privacy
