Contents:
* [PickStats](#pickstats)
* [OnwershipEntry](#onwershipentry)
* [PickStatsSerializer](#pickstatsserializer)
* [OwnershipEntrySerializer](#ownershipentryserializer)

### PickStats
```java
import java.util.List;

public class PickStats {
    private int diamondsBroken;
    private double damageDone;
    private List<OwnershipEntry> owners;

    public PickStats(int diamondsBroken, double damageDone, List<OwnershipEntry> owners) {
        this.diamondsBroken = diamondsBroken;
        this.damageDone = damageDone;
        this.owners = owners;
    }

    public int getDiamondsBroken() {
        return diamondsBroken;
    }

    public int adjustDiamondsBroken(int amt) {
        return this.diamondsBroken + amt;
    }

    public double getDamageDone() {
        return damageDone;
    }

    public double adjustDamageDone(double amt) {
        return this.damageDone + amt;
    }

    public List<OwnershipEntry> getOwners() {
        return this.owners;
    }
}
```

### OnwershipEntry
```java
import java.util.UUID;

public class OwnershipEntry {
    private final UUID owner;
    private final long startTime;
    private final long endTime;

    public OwnershipEntry(UUID owner, long startTime, long endTime) {
        this.owner = owner;
        this.startTime = startTime;
        this.endTime = endTime;
    }

    public UUID getOwner() {
        return owner;
    }

    public long getStartTime() {
        return startTime;
    }

    public long getEndTime() {
        return endTime;
    }
}
```

### PickStatsSerializer
```java
import io.github.mrblobman.nbt.*;

import java.util.ArrayList;
import java.util.List;

public class PickStatsSerializer implements NBTSerializer<PickStats>, NBTDeserializer<PickStats> {
    private static final String DIAMONDS_BROKEN_TAG = "diamonds";
    private static final String DAMAGE_DONE_TAG     = "damageDone";
    private static final String OWNER_HISTORY_TAG   = "owners";

    @Override
    public PickStats deserialize(NBTBaseTag nbtBaseTag, SerializationContext serializationContext) {
        if (!nbtBaseTag.isCompound())
            throw new NBTException("Base tag is not a compound tag");

        NBTCompoundTag tag = (NBTCompoundTag) nbtBaseTag;

        int diamondsBroken = tag.getInt(DIAMONDS_BROKEN_TAG);

        double damageDone = tag.getDouble(DAMAGE_DONE_TAG);

        NBTListTag ownersTag = tag.getList(OWNER_HISTORY_TAG);
        List<OwnershipEntry> owners = new ArrayList<>();
        for (int i = 0; i < ownersTag.size(); i++) {
            NBTBaseTag rawEntry = ownersTag.get(i);
            OwnershipEntry entry = serializationContext.deserialize(rawEntry, OwnershipEntry.class);
            owners.add(entry);
        }

        return new PickStats(diamondsBroken, damageDone, owners);
    }

    @Override
    public NBTBaseTag serialize(PickStats pickStats, SerializationContext serializationContext) {
        TagFactory factory = serializationContext.factory();

        NBTCompoundTag serializedStats = factory.newCompoundTag();

        NBTBaseTag<Integer> diamondsBroken = factory.newIntTag(pickStats.getDiamondsBroken());
        serializedStats.put(DIAMONDS_BROKEN_TAG, diamondsBroken);

        NBTBaseTag<Double> damageDone = factory.newDoubleTag(pickStats.getDamageDone());
        serializedStats.put(DAMAGE_DONE_TAG, damageDone);

        NBTListTag ownerHistory = factory.newListTag();
        for (OwnershipEntry entry : pickStats.getOwners()) {
            NBTBaseTag serializedEntry = serializationContext.serialize(entry);
            ownerHistory.add(serializedEntry);
        }
        serializedStats.put(OWNER_HISTORY_TAG, ownerHistory);
        
        return serializedStats;
    }
}
```

### OwnershipEntrySerializer
```java
import io.github.mrblobman.nbt.*;

import java.util.UUID;

public class OnwershipEntrySerializer implements NBTSerializer<OwnershipEntry>, NBTDeserializer<OwnershipEntry> {
    private static final String OWNER_TAG = "owner";
    private static final String FROM_TAG  = "from";
    private static final String TO_TAG    = "to";

    @Override
    public OwnershipEntry deserialize(NBTBaseTag nbtBaseTag, SerializationContext serializationContext) {
        if (!nbtBaseTag.isCompound())
            throw new NBTException("Base tag is not a compound tag");

        NBTCompoundTag tag = (NBTCompoundTag) nbtBaseTag;

        //We don't want to return a UUID with a zero value for the most or least sig bits as
        //it is too misleading.
        if (!tag.hasKeyOfUUID(OWNER_TAG))
            throw new NBTException("Owner tag is missing");

        UUID owner = tag.getUUID(OWNER_TAG);

        long from = tag.getLong(FROM_TAG);
        long to = tag.getLong(TO_TAG);

        return new OwnershipEntry(owner, from, to);
    }

    @Override
    public NBTBaseTag serialize(OwnershipEntry ownershipEntry, SerializationContext serializationContext) {
        TagFactory factory = serializationContext.factory();

        NBTCompoundTag tag = factory.newCompoundTag();

        tag.putUUID(OWNER_TAG, ownershipEntry.getOwner());

        tag.putLong(FROM_TAG, ownershipEntry.getStartTime());

        tag.putLong(TO_TAG, ownershipEntry.getEndTime());

        return tag;
    }
}
```