Indexes and Filters in Nodes
============================

Since NL storage is practically NoSQL, without a fixed field structure, this imposes certain peculiarities on filters and filters. Specifically, they must be provided separately by creating indexes. This means that filters operate on indexes specified in the configuration—both user-defined mechanisms and programmatic methods. Tasks such as searching by the key(s) of one or more nodes also apply to indexes.

Index Configuration
-------------------

.. image:: _static/index_config.png
   :scale: 75%
   :align: center

Configuration is performed through the class, Indexes tab

The following are specified:

* **Name** is the name that will be used in functions
* **Index Type** — use ``hash_index`` for exact matching and ``date_index`` for calendar-date ranges (see below).
* **Keys** – this can be a single field or a composite index of several fields separated by the | separator

Filtering in the node list (web version only)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. image:: _static/index_filter.png
   :scale: 75%
   :align: center

You can also define custom filters (filters) in the node list.

To do this, define:

* **Header** - the displayed name of the field (as it will appear in the node list)
* **Filter value type** - in addition to basic fields (string, number, Boolean), Node and Dataset fields are also available. For example, ``Node(Product)`` – filter by fields of the "Product" type
* **List available** – you can specify multiple values ​​in the filter as a list

Functions for working with indexes (for Python and NodaScript)
--------------------------------------------------------------

*Python functions return node objects, NodaScript returns the _id (as a string). To get the _data of a node, use the ``getData(_id)`` function*

**getByIndex(class_or_name, index_name, value)** – get a single value by index (or the first one)

NodaScript Example

.. code-block:: JavaScript

 sku_id = getByIndex("Product","barcode",_data.cam_barcode); //one value result
 if sku_id!=null {
 message(getData(sku_id).name); //getData return _data of node by _id
 }

Python Example

.. code-block:: Python

 res = getByIndex("Product","barcode","4690216127392")
 toast(str(res._data["name"]))

**findByIndex(class_or_name, index_name, value)** – get a list of _ids by condition (suitable for use with from_uid functions)

Date index: date_index
----------------------

``date_index`` is a declared index for filtering and ordering by the calendar date of a selected field. It uses an ordered SQL index rather than reading all node payloads and sorting them in Python.

In Designer, open the class and its Indexes tab, then set:

* **Name** — for example, ``by_document_date``;
* **Type** — ``date_index``;
* **Keys** — exactly one field, such as ``document_date``, or a nested dictionary path such as ``details.date``;
* **Show in filter panel** — enable it to expose the filter in the node list;
* **Filter label** — for example, “Document date”. The filter type is set to ``date`` for this index.

Example entry in the class's ``indexes``/``indexes_json`` definition:

.. code-block:: JSON

 {
   "name": "by_document_date",
   "kind": "date_index",
   "keys": "document_date",
   "filter_enabled": true,
   "filter_label": "Document date",
   "filter_type": "date"
 }

Composite keys separated by ``|`` are not supported for this type. Nested paths traverse dictionaries; they do not select array elements.

``YYYY-MM-DD``, ``YYYYMMDD``, and a date at the start of an ISO string normalize to a calendar day. For example, ``2026-12-11T23:59:59Z`` belongs to ``2026-12-11``. Time is discarded without converting the date to another time zone. This index does not provide time-of-day filtering.

Nodes with missing, empty or invalid dates are omitted. An invalid nonempty query bound, such as ``2026-02-30``, raises ``ValueError``. A range whose start is after its end is also invalid.

Building and maintaining a date index
-------------------------------------

Rebuild after adding the index, importing its definition into a database with existing nodes, or changing the indexed field in ``keys``. Use the class's standard index rebuild command or server-side Python:

.. code-block:: Python

 result = Invoice.rebuild_defined_indexes(
     config_uid=config_uid,
     index_names=["by_document_date"],
 )
 if not result["ok"]:
     raise RuntimeError(str(result))

``Invoice`` stands for a generated class in your solution. Rebuilding creates derived index data without running node business handlers or reposting documents.

Ordinary node creation, saves, date changes and deletion then maintain the index. ``date_index`` updates are synchronous even when other index types support background writes.

Queries against an unbuilt index or a changed field raise ``RuntimeError`` requesting a rebuild. A declared date-index query does not silently fall back to a complete payload scan. Do not rebuild on every save or list request.

Date ranges from Python
-----------------------

Both bounds are inclusive: a range from ``2026-12-01`` to ``2026-12-11`` includes all of those days. Pass ``None`` or an empty string for an open bound. Dates sort newest first by default, with internal IDs in the same direction to order nodes within a day.

.. code-block:: Python

 ids = Invoice.find_ids_by_date_index(
     "by_document_date",
     date_from="2026-12-01",
     date_to="2026-12-11",
     config_uid=config_uid,
     limit=100,
     descending=True,
 )
 data = Invoice.get_many_data(ids, config_uid=config_uid)

``find_ids_by_date_index()`` returns internal IDs and reads the index only. Fetch fields in bulk with ``get_many_data()``. ``find_by_date_index()`` accepts the same parameters and returns an ``ID -> Node`` dictionary. Without ``limit``, results are unbounded; use pages for large ranges.

The standard index lookup also supports an exact calendar day:

.. code-block:: Python

 ids = Invoice.find_ids_by_index(
     "by_document_date", "2026-12-11", config_uid=config_uid,
 )

Combine a range with other declared indexes using ``find_ids_by_index_filters()``. Conditions are AND-combined:

.. code-block:: Python

 ids = Invoice.find_ids_by_index_filters(
     [
         {"name": "by_document_date", "op": "between",
          "value": ["2026-12-01", "2026-12-11"]},
         {"name": "by_status", "op": "eq", "value": "posted"},
     ],
     config_uid=config_uid,
     limit=100,
 )

``by_status`` must also be declared in this class. Supported date-index operators are ``eq``, ``gte``, ``lte`` and ``between`` (alias ``range``). Supply ``between`` bounds as ``[from, to]`` or ``{"from": ..., "to": ...}``.

Pages and the web period filter
-------------------------------

.. code-block:: Python

 page = Invoice.page_by_index(
     "by_document_date",
     date_from="2026-12-01",
     date_to="2026-12-11",
     config_uid=config_uid,
     limit=100,
 )
 for node in page["items"]:
     print(node._data)

 if page["has_more"]:
     next_page = Invoice.page_by_index(
         "by_document_date",
         date_from="2026-12-01",
         date_to="2026-12-11",
         config_uid=config_uid,
         limit=100,
         cursor=page["next_cursor"],
     )

Results contain ``items`` (a list of ``Node`` objects), ``has_more`` and ``next_cursor``. The default page size is 100; requested sizes are clamped to 1–2000. Treat the cursor as an opaque continuation token. Reuse it unchanged with the same index, bounds and sort direction; start a new query when those change. A cursor does not create an isolated database snapshot during concurrent updates.

When enabled in the web list, the filter displays From and To date controls. Either bound may be empty. A completed calendar edit refreshes the filter; incomplete date input should not clear the selected range.

A declared ``date_index`` is separate from the legacy system index on ``_date_key`` and does not require copying the chosen field to ``_date``/``_date_key``. A document date is also distinct from system ``_created_date``: the web list's default creation order is not document-date order. Declare and select a business-date index explicitly.

Global Indexes
--------------

Indices can be used for any node, including those without a class. If key fields in _data are defined with the __ prefix, for example, __barcode , then this field is automatically considered a hash index and is indexed. It no longer has a class (nor any configuration), and the methods for working with it are:

**findByGlobalIndex(index: str, value)** – search by field, returns a list of _id's

**getByGlobalIndex(index: str, value)** – search by value, returns a single node (_id)
