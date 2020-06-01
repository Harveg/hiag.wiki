// persistence strategies have a name and definition and are referred to in the "Items" section

Strategies {

        everyHour : "0 0 * * * ?"

        everyDay  : "0 0 0 * * ?"

        //restoreOnStartup = initialize last value at startup

        // if no strategy is specified for an Item entry below, the default list will be used

       default = everyChange

}



/*

 * Each line in this section defines for which Item(s) which strategy(ies) should be applied.

 * You can list single items, use "*" for all items or "groupitem*" for all members of a group

 * Item (excl. the group Item itself).

 */

Items {

        // persist the Item state of Heating_Mode and Notifications_Active on every change and restore them from the db at startup

        Light*, Notifications_Active: strategy = everyChange, restoreOnStartup

        Fan*, Notifications_Active: strategy = everyChange, restoreOnStartup



        // additionally, persist all shelly things by every change            

        Shelly*, Notifications_Active: strategy = everyChange
}
