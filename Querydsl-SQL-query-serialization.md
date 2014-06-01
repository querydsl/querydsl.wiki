The serialization of Querydsl SQL serializes Querydsl queries into SQL Select queries by serializing the following parts of the QueryMetadata in this order:

WITH
* metadata.getFlags() (where Position.WITH)

* metadata.getFlags() (where Position.START)

SELECT
* metadata.getProjection()
 * metadata.getFlags() (where Position.AFTER_SELECT)
 * metadata.getFlags() (where Position.AFTER_PROJECTION)

FROM (and joins)
* metadata.getJoins()

WHERE
* metadata.getWhere()
  * metadata.getFlags() (where Position.BEFORE_FILTERS)
  * metadata.getFlags() (where Position.AFTER_FILTERS)

GROUP BY
* metadata.getGroupBy()
  * metadata.getFlags() (where Position.BEFORE_GROUP_BY)
  * metadata.getFlags() (where Position.AFTER_GROUP_BY)

HAVING 
* metadata.getHaving()
 * metadata.getFlags() (where Position.BEFORE_HAVING)
 * metadata.getFlags() (where Position.AFTER_HAVING)

ORDER BY
* metadata.getOrderBy()
 * metadata.getFlags() (where Position.BEFORE_ORDER)
 * metadata.getFlags() (where Position.AFTER_ORDER)

modifiers (LIMIT & OFFSET)
