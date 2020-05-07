Just insert date/time/datetime fields into Bootstrap 4 forms as normal...

```html
<div type="form-group">
  <label for="mydate1">My Date</label>
  <input type="date" class="form-control" id="mydate1">
</div>
```

The wp-tempus-dominus-auto plugin will detect all date/time/datetime fields, and magically apply [Tempus Dominus](https://tempusdominus.github.io/bootstrap-4/) to them.

If you won't want Tempus Dominus applied to a particular form, use:

```html
<div type="form-group">
  <label for="mydate1">My Date</label>
  <input type="date" class="form-control no-tempus-dominus" id="mydate1">
</div>
```

If you want to force Tempus Dominus to be applied to a field which doesn't have `type="date"` or similar, use:

```html
<div type="form-group">
  <label for="mydate1">My Date</label>
  <input type="text" class="form-control tempus-dominus" id="mydate1">
</div>
```

For time-only:

```html
<div type="form-group">
  <label for="mydate1">My Date</label>
  <input type="text" class="form-control tempus-dominus-time" id="mydate1">
</div>
```

For date-only:

```html
<div type="form-group">
  <label for="mydate1">My Date</label>
  <input type="text" class="form-control tempus-dominus-date" id="mydate1">
</div>
```

To use a particular format:

```html
<div type="form-group">
  <label for="mydate1">My Date</label>
  <input type="text" class="form-control" id="mydate1" data-tempus-dominus-format="DD/MM/YYYY">
</div>
```

To use a particular locale:

```html
<div type="form-group">
  <label for="mydate1">My Date</label>
  <input type="text" class="form-control" id="mydate1" data-tempus-dominus-locale="en-au">
</div>
```

Currently the default locale is "eb-gb". This might be made configurable some day.

You can link two input fields:

```html
<div type="form-group">
  <label for="mydate1">Start</label>
  <input type="datetime" class="form-control" id="mydate1">
</div>
<div type="form-group">
  <label for="mydate2">End</label>
  <input type="datetime" class="form-control" id="mydate2" data-tempus-dominus-linked="#start">
</div>
```

(You link from the end to the start, not the start to the end.)