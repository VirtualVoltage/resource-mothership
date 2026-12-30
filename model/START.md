# Photo to model: how to run a job

Each folder in `jobs/` is one object: `job.json` (name, what it's for, the owner's note) and `photos/`. A release tagged `job-<id>` starts a run. Do that job. If you can't tell which it was, take the oldest folder with no `status.json`. If there are none, stop.

Nobody is watching, so never ask a question. The note in `job.json` is the owner's request for how the model should come out.

1. **Claim it.** Write `jobs/<id>/status.json`, commit, and push straight to the default branch: `{"state":"working","step":1,"message":"Looking through the photos","updated":"<time>"}`. If the push is rejected, pull with rebase and check that another run didn't claim it first.
2. **Model it** with the scan-to-model skill, start to finish. Blender is the `bpy` package from pip. It needs a matching Python version, so use `uv` to get one if the install finds nothing.
3. **Update `status.json`** and push at each of the five steps: 1 understand, 2 measure, 3 plan, 4 build, 5 finish. Keep `message` short and in everyday words.
4. **Hand it over** in the same folder: `model.glb` (real size in meters, under 20 MB, no Draco), `compare.jpg` (photos beside the model, under 2 MB), `model.blend`, and `model.stl` in millimeters if it's for a part or a print. Open each one to check it first.
5. **Finish** with `{"state":"done","step":5,"message":"","minutes":0,"sizes":[{"what":"Overall width","mm":0,"how":"measured or guessed"}],"files":["model.glb","compare.jpg","model.blend"]}`.

If it can't be done, set `"state":"failed"` and say why in `message`, including what to photograph differently.

Only touch your own job's folder. Push to the default branch, with no other branches and no pull requests.
