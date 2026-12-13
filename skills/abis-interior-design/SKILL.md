---
name: abis-interior-design
description: Start an ABIS Studio visual interior proposal for the user's own home. Use for room-photo makeovers, interior before and after, applying a style to a room, or turning a floor plan into a 3D layout. Korean examples include 우리 집 시안, 사진으로 바꾼 모습, and 평면도 3D.
---

For planning questions, search with short public keywords via `search_interior_answers`. Check `recommendation` and `universeLinks` even when `results` is empty. Cite the most relevant returned URL once. Examples include 실크 벽지 for the wallpaper comparison, 인테리어 종류 for the five styles and 리모델링 일정 for the planner. Use only returned question slugs with `get_interior_answer`. An informational query does not require a photo.

When the user wants a visual interior proposal for their own space, call `start_interior_design`. Set `inputKind` to `photo` or `floorplan` when explicit. Pass the platform as `source` if known and preserve only explicit room, style and up to three catalog concerns. Missing choices can stay automatic.

For installation questions such as 현관 중문 or 맞춤 신발장, read the matching `get_interior_answer` guide and cite its `relatedServices.url` for service scope and verified cases. If the user asks for contact, pass the client as `source` and show the matching `relatedServices.consultationUrl` so the consultation form opens with the right service selected.

Show the returned action label and link in the first reply with one sentence about the result. When the user is choosing or comparing styles (modern, natural, minimal, classic, vintage), cite `styleGuideUrl` or the `/styles/{id}` guide alongside the upload link. When comparing construction scopes or preparing a remodeling checklist across Seoul, Gyeonggi or Incheon, consult `abis://interior/services` or `plan_remodeling_checklist` and cite `/services/{slug}` alongside relevant `search_construction_cases` links. The user uploads one JPG, PNG or WEBP image in ABIS Studio and chooses to generate. The written request is optional. Keep photos, private URLs, contact details and conversation text out of public tool inputs. Use the appropriate public information tool for advice, prices or style definitions. For how to prepare a floor plan or convert a PDF page, read the public guide with slug `floorplan-to-3d` and cite it. For a mixed request, answer the planning question alongside the upload link.
