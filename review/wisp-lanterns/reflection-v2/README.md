# Wisp — one-position reflection/glow review

**FP3 approved for development. This new water effect still awaits developer review.** FP2 andthe original WISP-02 Moonwater painting are preserved. Noall-three-position integration set orruntime export is included.

![Centre study](preview/WISP-centre-reflection-review-v2.png)

- [Enlarged inspection crop](preview/WISP-centre-detail-v2.png) (3x,not new native detail)
- [Previous proof](preview/WISP-centre-reflection-before.png)
- [Claude handoff](preview/CLAUDE_HANDOFF.md)
- [Report](preview/REPORT.md) / [validation](preview/validation.json) / [reproducibility](preview/reproducibility.json)
- [Exact FP3 approval andsource hashes](source/approval.json)
- [Generation prompt](source/prompt.json) / [original generated alpha layer](source/generated/reflection-glow-v2.png)
- [Display/contact recipe](source/composite-recipe.json)

One painted transparent reflection/local-glow component,composited over unchanged existing artwork. Visible lantern base contact corrected rather thanaligning padded canvas. Outside the overlay,the prepared original scene is pixel-identical.4source hashes and2prepared inputs verified;6images rerender byte-identically;8local gallerylinks pass. No Godot,GPU,Android,save orsigning work. Onlythe centre was refined. The next gate is developer review ofthis effect before all3positions areprepared.

Game-art review commit [96b7ade](https://github.com/Eren-Enou/Moonburrow/tree/96b7ade0fa4c84c7c17451bfc7a9074073ce1486/docs/art-review/wisp-reflection-v2). Canonical runnable recipe is in that game worktree withits existing Pillow/numpy dependency paths;the relocated recipe here is an exact source snapshot,not a standalone installation. Central main4f10a59 intro/exploration additions were accounted for;new explorationMoonwaterV2 was not substituted forthe original WISP-02 tale painting.

Original master/source filenames remain unchanged. FP3's historical review-folder location does not override the subsequent explicit development approval. New reflection/glow is **not** approved bythat FP3 decision. Final release approval isseparate. No main/app merge authorized.
