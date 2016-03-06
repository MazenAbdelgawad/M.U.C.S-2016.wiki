using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Danate
{
    class Program
    {
        static void Main(string[] args)
        {
            //for (int i = 0; i < 77; i++)
            //    for (int j = 0; j < 77; j++)
            //        if (i + j == 76 && i - j == 38)
            //            Console.WriteLine(" i = " + i + "\n j = " + j + "\n i/j = " + (i / j));


            //---------------------------------------------------

            int a, b, c, z, a1, b1, c1, x, y;
            Console.WriteLine("enter ax+by+c=0\n\n");
            Console.WriteLine("enter a");
            a = int.Parse(Console.ReadLine());
            Console.WriteLine("enter b");
            b = int.Parse(Console.ReadLine());
            Console.WriteLine("enter c");
            c = int.Parse(Console.ReadLine());
            Console.WriteLine("\n\nenter a2x+b2y+c2=0\n\n");
            Console.WriteLine("enter a2");
            a1 = int.Parse(Console.ReadLine());
            Console.WriteLine("enter b2");
            b1 = int.Parse(Console.ReadLine());
            Console.WriteLine("enter c2");
            c1 = int.Parse(Console.ReadLine());
            y = (a * c1 - c * 1) / (b * a1 - a * b1);
            x = (-c - b * y / a);
            Console.WriteLine("x= " + x + "\ny= " + y);





            Console.ReadKey();

        }
    }
}

