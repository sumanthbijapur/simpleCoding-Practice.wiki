using System;
using System.Collections;
using System.Collections.Generic;
namespace Queue
{
    class Queue
    {
        static void Main(String[] args)
        {
            Dictionary<int, string> My_dict1 =
                          new Dictionary<int, string>();
            My_dict1.Add(1234, "Sumanth");
            My_dict1.Add(2345, "Pramod");
            My_dict1.Add(12590, "Sanjeev");

            foreach (KeyValuePair<int, string> ele1 in My_dict1)
            {
                Console.WriteLine("{0} and {1}", ele1.Key, ele1.Value);
            }
            Console.WriteLine();

            Dictionary<String, String> My_dict2 = new Dictionary<string, string>();
            My_dict2.Add("Sumanth", "Dathatreya");
            My_dict2.Add("Anoop", "Dathatreya");
            My_dict2.Add("Anup", "Developer");

            foreach (KeyValuePair<String, String> ele2 in My_dict2)
            {
                Console.WriteLine("{0} and {1}", ele2.Value, ele2.Key);
            }
            Console.WriteLine();

            Dictionary<String, String> My_dict4 = new Dictionary<string, string>();
            My_dict4.Add("USA ", "Country");
            My_dict4.Add("India", "Pervagilla");
            My_dict4.Add("Hi all ", "Greedy Algortihm");
            foreach(KeyValuePair<String ,String>ele3 in My_dict4)
            {
                Console.WriteLine("{0} and {1}",ele3.Value, ele3.Key);  
            }
            Console.WriteLine();
        }
    }
}