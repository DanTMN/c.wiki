
class Vector
{
	int firstind;
	int length;

	int * V;

public:	void Cinn() {
		V[0];
	}
	Vector() 
	{
		firstind = 0;
		length = 5;
		V = new int[length];
		for (int i = 0; i < length; i++)
			V[i] = rand() % 10+1;
	}
	Vector(int size) 
	{
		firstind = 0;
		length = size;
		V = new int[length];
		for (int i = 0; i < length; i++)
			V[i] = rand() % 10+1;
	}
	Vector(int a, int b) 
	{
		firstind = a;
		length = b - a;
		V = new int[length];
		for (int i = 0; i < length; i++)
			V[i] = rand() % 12+1;
	}
	friend void PrintMas(Vector a [],int b);
	friend istream& operator >> (istream& is,Vector& dt);
	void PrintMas()
	{
		for (int i = 0; i < length; i++)
			cout << V[i] << '\t';
		cout << endl;
	}
	void PrintMas(int a, int b) 
	{
		if (a >= firstind && b < firstind + length)
		{
			for (int i = a - firstind; i <= b - firstind; i++)
				cout << V[i] << '\t';
			cout << endl;
		}
		else cout << "Неверный диапозон индексов" << endl;
	}
	int &operator[] (int k) 
	{
		k = abs(k);
		k = firstind + k;
		if (k < firstind + length)
		{
			return V[k];
		}
		else
		{ 
			cout << "Элемента с индексом [" << k << "] вышел за предел массива ";
			
		}

	}
	Vector operator + (Vector a) 
	{
		if (this->firstind == a.firstind && this->length == a.length)
		{
			Vector b(length);
			for (int i = 0; i < length; i++)
				b[i] = V[i] + a[i];
			return b;
		}
		cout << "Erors: массивы с разным диапазоном индексов!";
		return NULL;
	}
	Vector operator - (Vector a) 
	{
		if (this->firstind == a.firstind && this->length == a.length)
		{
			Vector b(length);
			for (int i = 0; i < length; i++)
				b[i] = V[i] - a[i];
			return b;
		}
		cout << "Erors: массивы с разным диапазоном индексов!";
		return NULL;
	}
	Vector operator * (int C)
	{
		Vector b(length);
		for (int i = 0; i < length; i++)
			b[i] = V[i] * C;
		return b;
	}
	Vector operator / (int C) 
	{
		Vector b(length);
		for (int i = 0; i < length; i++)
			b[i] = V[i] / C;
		return b;
	}
};
void PrintMas(Vector a[], int b) {
	for (int i = 0; i < b; i++)
	{
		Vector b = a[i];
		for (int j =0; j < b.length; j++) {
			cout << b.V[j] << '\t';
		}
		cout << endl;
	}
	cout << endl;
}
istream& operator >> (istream& is, Vector& dt)
{
	is >> dt.firstind>>dt.length>>dt.V[0];  
	return is;
}
void main()
{
	setlocale(LC_ALL, "Russian"); 
	Vector A [7];
	A[0]=Vector();
	A[1]=Vector(10);
	A[2] = Vector();
	A[3] = Vector(3, 10);
	A[4] = Vector(10);
	A[5] = Vector();
	A[6] = Vector();
	Vector b = Vector(1);
	cin >> b;
	b.PrintMas();
	cout << "Вывод массива векторов: "<<endl;
	PrintMas(A, 5);
	cout << "Вывод элемента с индексом [0]: " << A[0][0] << endl;
	cout << "Вывод элемента с индексом [5]: "  << endl;
	cout << A[0][5] << endl;
	cout << "Вывод вектора [6], суммы  векторов 1 и 3"<<endl;
    A[5] = A[0] + A[2]; A[5].PrintMas();
	cout << "Вывод вектора [7] разности векторов 6 и 3"<<endl;
	A[6] = A[5] - A[2]; A[6].PrintMas();
	cout  << "[7]=[7]*2" << endl;
	A[6] =  A[6]*2; A[6].PrintMas();
	cout << "[7] = [7] / 2: " << endl;
	A[6] = A[6] / 2; A[6].PrintMas();

}


