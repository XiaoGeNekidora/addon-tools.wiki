# Named Sword
A sword with unstable power. Released in Post 5.11.
# Usage
It can be used as normal swords and there will be a tooltip tell you what's the damage addon. But it will break blocks in Creative modes, be careful. The damage depends on the sword's name and your username.
# Formula
We used hashing to find out the damage addon. The detailed code is shown belowm where _NamedSwordP_ and _NamedSwordMod_ can be changed in Config file.
```java
         /**
	 * Return the attack damage
	 * @param playerIn 
	 * @param stack 
	 * @return
	 */
	private Integer getAttack(ItemStack stack, EntityLivingBase playerIn) {
		String s1=stack.getDisplayName(); //Get the sword's name
		String s2=playerIn.getName(); //Get the username
		int p=ConfigWriter.NamedSwordP;
		int md=ConfigWriter.NamedSwordMod;
                //Run hashing
		int hsh=0;
		for(int i=0;i<s1.length();i++){
			hsh+=s1.charAt(i);
			hsh*=p;
			hsh%=md;
		}
		for(int i=0;i<s2.length();i++){
			hsh+=s2.charAt(i);
			hsh*=p;
			hsh%=md;
		}
		return hsh;
	}
```
# More
It cannot be enchanted, but can be repaired.