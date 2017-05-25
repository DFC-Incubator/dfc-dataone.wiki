* explain the DataObjectMetadataUtils.getStartDatetime function and why last modified is not just from the iRODS catalog

* what repository functionality is needed in the api to signal the successful or unsuccessful cataloging of an object via DataOne (what's the tick-tock of harvesting and what happens?)

* Is every data access (including outside of dataONE access) to be counted?

DfcRepoService method...don't know what this is

```java

// TODO: what is this?
		for (Identifier id : ids) {
			DataObject dataObject;
			dataObject = null; // TODO://recast
								// getDataObjectFromIdentifier(id);

			if (dataObject != null) {
				Date modifiedDate = dataObject.getUpdatedAt();

				if (matchesFromDate(fromDate, modifiedDate) && matchesToDate(toDate, modifiedDate) &&
				// matchesFormatId(formatId, dataObject) && support not
				// required
						matchesReplicaStatus(replicaStatus)) {
					dataObjectListTmp.add(dataObject);
				}
			}
		}

```