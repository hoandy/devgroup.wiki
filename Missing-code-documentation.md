# Ship.cs
> public int Column { get { return _col; } }

public Direction Direction {
	get { return _direction; }
}

public Ship(ShipName ship)
{
	_shipName = ship;
	_tiles = new List<Tile>();

	//gets the ship size from the enumarator
	_sizeOfShip = (int) _shipName;
}
..

public void Hit() { _hitsTaken = _hitsTaken + 1; }

..

public bool IsDestroyed { get { return Hits == Size; } }