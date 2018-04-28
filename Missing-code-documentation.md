# Ship.cs
public int Column { get { return _col; } }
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
public void Hit() { _hitsTaken = _hitsTaken + 1; }

public bool IsDestroyed { get { return Hits == Size; } }
# Player.cs
public Player(BattleShipsGame controller) { _game = controller; _playerGrid = new SeaGrid(_Ships);

	//for each ship add the ships name so the seagrid knows about them
	foreach (ShipName name in Enum.GetValues(typeof(ShipName))) {
		if (name != ShipName.None) {
			_Ships.Add(name, new Ship(name));
		}
	}

	RandomizeDeployment();
}
.. public int Hits { get { return _hits; } }

...

public int Score { get { if (IsDestroyed) { return 0; } else { return (Hits * 12) - Shots - (PlayerGrid.ShipsKilled * 20); } } }

..

IEnumerator IEnumerable.GetEnumerator() { return GetShipEnumerator(); }

..

public virtual void RandomizeDeployment() { bool placementSuccessful = false; Direction heading = default(Direction);

	//for each ship to deploy in shipist

	foreach (ShipName shipToPlace in Enum.GetValues(typeof(ShipName))) {
		if (shipToPlace == ShipName.None)
			continue;

		placementSuccessful = false;

		//generate random position until the ship can be placed
		do {
			int dir = _Random.Next(2);
			int x = _Random.Next(0, 11);
			int y = _Random.Next(0, 11);


			if (dir == 0) {
				heading = Direction.UpDown;
			} else {
				heading = Direction.LeftRight;
			}

			//try to place ship, if position unplaceable, generate new coordinates
			try {
				PlayerGrid.MoveShip(x, y, shipToPlace, heading);
				placementSuccessful = true;
			} catch {
				placementSuccessful = false;
			}
		} while (!placementSuccessful);
	}
}