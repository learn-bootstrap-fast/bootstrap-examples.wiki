## In Quiz 1, do a find and replace

**Find each instance of:**

`wrapper`

**And replace it with: **

`wrapper col-xs-12 col-sm-6 col-md-4 col-lg-3 col-xl-2`

## In Quiz 1, make the following change.

**Replace**

```
<div id="score">
<button  onclick="scoreExam()">Grade</button>
</div>
```

**With**

```
<!-- Button trigger modal -->
<button type="button" class="btn btn-primary" onclick="scoreExam()" data-toggle="modal" data-target="#exampleModal">
  Finish
</button>

<!-- Modal -->
<div class="modal fade" id="exampleModal" tabindex="-1" aria-labelledby="exampleModalLabel" aria-hidden="true">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <h5 class="modal-title" id="exampleModalLabel">Quiz Results</h5>
        <button type="button" class="close" data-dismiss="modal" aria-label="Close">
          <span aria-hidden="true">&times;</span>
        </button>
      </div>
      <div id="score" class="modal-body">

      </div>
      <div class="modal-footer">
        <button type="button" class="btn btn-secondary" data-dismiss="modal">Close</button>
        <button type="button" class="btn btn-primary">Save changes</button>
      </div>
    </div>
  </div>
</div>
```