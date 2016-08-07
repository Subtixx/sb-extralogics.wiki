```
datawire.init()
datawire.onNodeConnectionChange()
datawire.update()
datawire.createConnectionTable()

-- @param nodeId the node to be queried
-- @returns true if there is a recipient connected to the node
datawire.isOutboundNodeConnected(nodeId)

--- Sends data to another datawire object
-- @param data the data to be sent
-- @param dataType the data type to be sent ("boolean", "number", "string", "area", etc.)
-- @param nodeId the outbound node id to send to, or "all" for all outbound nodes
-- @returns true if at least one object successfully received the data
datawire.sendData(data, dataType, nodeId)

--- Receives data from another datawire object
-- @param data (args[1]) the data received
-- @param dataType (args[2]) the data type received ("boolean", "number", "string", "area", etc.)
-- @param sourceEntityId (args[3]) the id of the sending entity, which can be use for an imperfect node association
-- @returns true if valid data was received
datawire.receiveData(_, _, args)
```

Sample:
```
function init(virtual)
    if virtual then return end
    datawire.init()
end

function onNodeConnectionChange()
    datawire.onNodeConnectionChange()
end

function update(dt)
    datawire.update()
end
```